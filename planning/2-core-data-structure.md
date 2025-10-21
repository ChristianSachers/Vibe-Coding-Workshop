# Phase 2: Core Data Structure (JSON Files)

## Phase Overview

This phase focuses on designing robust JSON schemas for all core entities, implementing comprehensive data validation functions, creating utility operations for complex data relationships, and establishing seed data for testing. The deliverables include a complete data layer that handles the many-to-many relationships between departments, products, stakeholders, and release notes with full validation and error handling.

**Estimated Duration**: 3 hours
**Primary Objective**: Establish a reliable, type-safe data foundation that supports complex entity relationships

## Detailed Task Breakdown

### Task 2.1: JSON Schema Design & Implementation (60 minutes)
- Design comprehensive schemas for all four core entities
- Implement many-to-many relationship structures
- Create UUID-based ID generation system
- Establish data consistency rules and constraints

### Task 2.2: Data Validation Functions (45 minutes)
- Implement entity-specific validation rules
- Create relationship validation (foreign key constraints)
- Add data integrity checks for updates and deletions
- Implement sanitization functions for user input

### Task 2.3: Advanced Data Operations (60 minutes)
- Create CRUD operations with relationship awareness
- Implement complex queries (joins, filters, aggregations)
- Add batch operations for efficient data manipulation
- Create data migration utilities for schema changes

### Task 2.4: Seed Data Creation (30 minutes)
- Generate realistic test data for all entities
- Create diverse relationship patterns for testing
- Implement data seeding utilities
- Verify data integrity across all relationships

### Task 2.5: Data Utility Integration (15 minutes)
- Integrate new functions with existing storage utilities
- Update type definitions based on schema requirements
- Create data access layer abstraction
- Document all data operations and utility functions

## Acceptance Criteria

- [ ] All JSON schemas validate correctly with sample data
- [ ] Many-to-many relationships maintain data integrity
- [ ] CRUD operations handle relationships properly
- [ ] Data validation prevents invalid entity states
- [ ] Seed data covers all major use cases and edge cases
- [ ] Complex queries return accurate results
- [ ] Batch operations maintain transactional consistency
- [ ] All data operations include proper error handling
- [ ] Foreign key relationships are enforced programmatically
- [ ] Data utility functions are thoroughly documented

## Technical Implementation Guide

### Enhanced Entity Schemas

```typescript
// src/types/schemas.ts
import { z } from 'zod';

export const DepartmentSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(100),
  description: z.string().optional(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

export const ProductSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(100),
  description: z.string().optional(),
  departmentIds: z.array(z.string().uuid()).min(1),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

export const StakeholderSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1).max(100),
  email: z.string().email(),
  role: z.enum(['reader', 'writer']),
  subscribedProductIds: z.array(z.string().uuid()),
  lastVisit: z.string().datetime().optional(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

export const ReleaseNoteSchema = z.object({
  id: z.string().uuid(),
  title: z.string().min(1).max(200),
  content: z.string().min(1),
  productId: z.string().uuid(),
  departmentId: z.string().uuid(),
  authorId: z.string().uuid(),
  publishedAt: z.string().datetime(),
  version: z.string().optional(),
  tags: z.array(z.string()).optional(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

export type Department = z.infer<typeof DepartmentSchema>;
export type Product = z.infer<typeof ProductSchema>;
export type Stakeholder = z.infer<typeof StakeholderSchema>;
export type ReleaseNote = z.infer<typeof ReleaseNoteSchema>;
```

### Advanced Data Operations

```typescript
// src/lib/dataOperations.ts
import { v4 as uuidv4 } from 'uuid';
import { readJsonFile, writeJsonFile } from './storage';
import { Department, Product, Stakeholder, ReleaseNote } from '../types/schemas';

export class DataManager {
  // CRUD Operations with Relationship Handling
  async createProduct(productData: Omit<Product, 'id' | 'createdAt' | 'updatedAt'>): Promise<Product> {
    // Validate department relationships
    await this.validateDepartmentIds(productData.departmentIds);

    const product: Product = {
      ...productData,
      id: uuidv4(),
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
    };

    const products = await readJsonFile<Product>('products.json');
    products.push(product);
    await writeJsonFile('products.json', products);
    return product;
  }

  async updateProduct(id: string, updates: Partial<Omit<Product, 'id' | 'createdAt'>>): Promise<Product> {
    const products = await readJsonFile<Product>('products.json');
    const index = products.findIndex(p => p.id === id);

    if (index === -1) {
      throw new Error(`Product with id ${id} not found`);
    }

    if (updates.departmentIds) {
      await this.validateDepartmentIds(updates.departmentIds);
    }

    products[index] = {
      ...products[index],
      ...updates,
      updatedAt: new Date().toISOString(),
    };

    await writeJsonFile('products.json', products);
    return products[index];
  }

  async deleteProduct(id: string): Promise<void> {
    // Check for dependent release notes
    const releaseNotes = await readJsonFile<ReleaseNote>('release-notes.json');
    const dependentNotes = releaseNotes.filter(rn => rn.productId === id);

    if (dependentNotes.length > 0) {
      throw new Error(`Cannot delete product: ${dependentNotes.length} release notes depend on it`);
    }

    // Remove from stakeholder subscriptions
    await this.removeProductFromSubscriptions(id);

    // Delete the product
    const products = await readJsonFile<Product>('products.json');
    const filtered = products.filter(p => p.id !== id);
    await writeJsonFile('products.json', filtered);
  }

  // Complex Query Operations
  async getProductsWithDepartments(): Promise<Array<Product & { departments: Department[] }>> {
    const [products, departments] = await Promise.all([
      readJsonFile<Product>('products.json'),
      readJsonFile<Department>('departments.json'),
    ]);

    return products.map(product => ({
      ...product,
      departments: departments.filter(d => product.departmentIds.includes(d.id)),
    }));
  }

  async getStakeholderSubscriptions(stakeholderId: string): Promise<Array<Product & { departments: Department[] }>> {
    const stakeholders = await readJsonFile<Stakeholder>('stakeholders.json');
    const stakeholder = stakeholders.find(s => s.id === stakeholderId);

    if (!stakeholder) {
      throw new Error(`Stakeholder with id ${stakeholderId} not found`);
    }

    const productsWithDepartments = await this.getProductsWithDepartments();
    return productsWithDepartments.filter(p => stakeholder.subscribedProductIds.includes(p.id));
  }

  async getReleaseNotesByDateRange(startDate: string, endDate: string): Promise<Array<ReleaseNote & { product: Product; department: Department; author: Stakeholder }>> {
    const [releaseNotes, products, departments, stakeholders] = await Promise.all([
      readJsonFile<ReleaseNote>('release-notes.json'),
      readJsonFile<Product>('products.json'),
      readJsonFile<Department>('departments.json'),
      readJsonFile<Stakeholder>('stakeholders.json'),
    ]);

    const filteredNotes = releaseNotes.filter(rn =>
      rn.publishedAt >= startDate && rn.publishedAt <= endDate
    );

    return filteredNotes.map(note => {
      const product = products.find(p => p.id === note.productId);
      const department = departments.find(d => d.id === note.departmentId);
      const author = stakeholders.find(s => s.id === note.authorId);

      if (!product || !department || !author) {
        throw new Error(`Incomplete data for release note ${note.id}`);
      }

      return { ...note, product, department, author };
    });
  }

  // Relationship Validation
  private async validateDepartmentIds(departmentIds: string[]): Promise<void> {
    const departments = await readJsonFile<Department>('departments.json');
    const existingIds = new Set(departments.map(d => d.id));

    const invalidIds = departmentIds.filter(id => !existingIds.has(id));
    if (invalidIds.length > 0) {
      throw new Error(`Invalid department IDs: ${invalidIds.join(', ')}`);
    }
  }

  private async removeProductFromSubscriptions(productId: string): Promise<void> {
    const stakeholders = await readJsonFile<Stakeholder>('stakeholders.json');
    const updated = stakeholders.map(s => ({
      ...s,
      subscribedProductIds: s.subscribedProductIds.filter(id => id !== productId),
      updatedAt: new Date().toISOString(),
    }));
    await writeJsonFile('stakeholders.json', updated);
  }
}
```

### Seed Data Generation

```typescript
// src/lib/seedData.ts
import { v4 as uuidv4 } from 'uuid';
import { writeJsonFile } from './storage';
import { Department, Product, Stakeholder, ReleaseNote } from '../types/schemas';

export async function generateSeedData(): Promise<void> {
  const now = new Date().toISOString();

  // Departments
  const departments: Department[] = [
    {
      id: uuidv4(),
      name: 'Frontend Engineering',
      description: 'User interface and experience team',
      createdAt: now,
      updatedAt: now,
    },
    {
      id: uuidv4(),
      name: 'Backend Engineering',
      description: 'Server-side and API development',
      createdAt: now,
      updatedAt: now,
    },
    {
      id: uuidv4(),
      name: 'DevOps',
      description: 'Infrastructure and deployment',
      createdAt: now,
      updatedAt: now,
    },
  ];

  // Products
  const products: Product[] = [
    {
      id: uuidv4(),
      name: 'Customer Portal',
      description: 'Main customer-facing application',
      departmentIds: [departments[0].id, departments[1].id],
      createdAt: now,
      updatedAt: now,
    },
    {
      id: uuidv4(),
      name: 'Admin Dashboard',
      description: 'Internal administration tools',
      departmentIds: [departments[0].id, departments[1].id],
      createdAt: now,
      updatedAt: now,
    },
    {
      id: uuidv4(),
      name: 'API Gateway',
      description: 'Central API management system',
      departmentIds: [departments[1].id, departments[2].id],
      createdAt: now,
      updatedAt: now,
    },
  ];

  // Stakeholders
  const stakeholders: Stakeholder[] = [
    {
      id: uuidv4(),
      name: 'John Smith',
      email: 'john.smith@company.com',
      role: 'writer',
      subscribedProductIds: [products[0].id, products[1].id],
      createdAt: now,
      updatedAt: now,
    },
    {
      id: uuidv4(),
      name: 'Sarah Johnson',
      email: 'sarah.johnson@company.com',
      role: 'reader',
      subscribedProductIds: [products[0].id],
      lastVisit: new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString(), // 1 day ago
      createdAt: now,
      updatedAt: now,
    },
    {
      id: uuidv4(),
      name: 'Mike Chen',
      email: 'mike.chen@company.com',
      role: 'writer',
      subscribedProductIds: [products[1].id, products[2].id],
      createdAt: now,
      updatedAt: now,
    },
  ];

  // Release Notes
  const releaseNotes: ReleaseNote[] = [
    {
      id: uuidv4(),
      title: 'Customer Portal v2.1.0 - Enhanced Search',
      content: 'Improved search functionality with advanced filters and real-time suggestions.',
      productId: products[0].id,
      departmentId: departments[0].id,
      authorId: stakeholders[0].id,
      publishedAt: new Date(Date.now() - 2 * 24 * 60 * 60 * 1000).toISOString(), // 2 days ago
      version: '2.1.0',
      tags: ['feature', 'search', 'ui'],
      createdAt: now,
      updatedAt: now,
    },
    {
      id: uuidv4(),
      title: 'API Gateway Security Update',
      content: 'Security patches and performance improvements for API authentication.',
      productId: products[2].id,
      departmentId: departments[1].id,
      authorId: stakeholders[2].id,
      publishedAt: new Date(Date.now() - 1 * 24 * 60 * 60 * 1000).toISOString(), // 1 day ago
      version: '1.3.2',
      tags: ['security', 'performance'],
      createdAt: now,
      updatedAt: now,
    },
  ];

  // Write all seed data
  await Promise.all([
    writeJsonFile('departments.json', departments),
    writeJsonFile('products.json', products),
    writeJsonFile('stakeholders.json', stakeholders),
    writeJsonFile('release-notes.json', releaseNotes),
  ]);

  console.log('Seed data generated successfully!');
}
```

## Dependency Mapping

### Prerequisites
- Completed Phase 1: Functional Next.js application with JSON storage utilities
- UUID library for ID generation
- Zod library for schema validation

### Inputs for Next Phase
- Complete JSON schemas with validation
- Advanced data operations with relationship handling
- Seed data for testing and development
- Data integrity validation functions
- Complex query capabilities

## Risk Assessment

### High Risk
- **Data Consistency**: Complex relationships may lead to orphaned records
  - *Mitigation*: Implement referential integrity checks and cascade operations
- **Performance**: Large JSON files may cause memory issues
  - *Mitigation*: Implement pagination and data streaming for large datasets

### Medium Risk
- **Schema Evolution**: Future schema changes may break existing data
  - *Mitigation*: Create migration utilities and version schema files
- **Concurrent Access**: Multiple operations may cause data corruption
  - *Mitigation*: Implement file locking mechanism for write operations

### Low Risk
- **Validation Overhead**: Complex validation may slow operations
  - *Mitigation*: Cache validation results and optimize validation logic

## Testing Requirements

### Unit Tests
- [ ] All CRUD operations work correctly
- [ ] Schema validation catches invalid data
- [ ] Relationship integrity is maintained
- [ ] Complex queries return accurate results
- [ ] Seed data generation completes without errors

### Integration Tests
- [ ] Cross-entity operations maintain consistency
- [ ] Batch operations handle errors gracefully
- [ ] File system operations work across different environments
- [ ] Data migration utilities work correctly

### Data Integrity Tests
- [ ] Foreign key constraints are enforced
- [ ] Cascade deletes work properly
- [ ] Orphaned records are prevented
- [ ] Relationship updates maintain consistency

## Handoff Procedures

### Completion Checklist
- [ ] All JSON schemas implemented and tested
- [ ] Data validation functions comprehensive and robust
- [ ] CRUD operations handle all entity types
- [ ] Complex queries support application requirements
- [ ] Seed data covers major use cases
- [ ] Data integrity mechanisms in place
- [ ] Documentation complete for all functions

### Deliverables for Phase 3
1. **Complete Data Layer**: All entities with full CRUD operations
2. **Validation System**: Comprehensive data validation and integrity
3. **Relationship Management**: Many-to-many relationship handling
4. **Query Capabilities**: Complex data retrieval and aggregation
5. **Seed Data**: Realistic test data for development

### Documentation Requirements
- Document all data schemas and validation rules
- Provide examples for complex query operations
- Create troubleshooting guide for data consistency issues
- Document relationship constraints and business rules

### Known Issues for Next Phase
- API routes need implementation to expose data operations
- Authentication system requires integration with data layer
- Error handling needs expansion for API responses
- Performance optimization may be needed for large datasets

This phase establishes a robust data foundation that supports the complex relationship requirements of the Release Notes application while maintaining data integrity and providing the query capabilities needed for the user interface.