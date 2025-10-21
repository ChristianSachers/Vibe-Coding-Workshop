# Phase 3: Basic API Routes

## Phase Overview

This phase implements a comprehensive API layer that exposes all data operations through RESTful endpoints, establishes session-based authentication middleware, implements robust error handling and response standardization, and creates the data persistence layer. The deliverables include fully functional API routes for all entities, authentication system, and comprehensive error handling that provides a stable foundation for the frontend application.

**Estimated Duration**: 3.5 hours
**Primary Objective**: Create a secure, reliable API layer that exposes all data operations with proper authentication and error handling

## Detailed Task Breakdown

### Task 3.1: RESTful API Route Structure (45 minutes)
- Implement CRUD endpoints for all four core entities
- Establish consistent URL patterns and HTTP method conventions
- Create API response standardization middleware
- Set up request/response logging for debugging

### Task 3.2: Authentication Middleware Implementation (60 minutes)
- Create session-based authentication system
- Implement role-based access control (reader/writer)
- Add JWT token generation and validation
- Create login/logout endpoints with secure session management

### Task 3.3: Advanced API Operations (75 minutes)
- Implement complex query endpoints with filtering
- Create aggregation endpoints for dashboard data
- Add batch operation endpoints for efficiency
- Implement relationship-aware CRUD operations

### Task 3.4: Error Handling & Validation (45 minutes)
- Create comprehensive error handling middleware
- Implement request validation with detailed error messages
- Add rate limiting and security headers
- Create consistent error response format

### Task 3.5: Data Persistence & Transaction Safety (30 minutes)
- Implement atomic operations for data consistency
- Add file locking for concurrent access protection
- Create backup and recovery mechanisms
- Implement data export/import utilities

### Task 3.6: API Documentation & Testing (15 minutes)
- Create API endpoint documentation
- Add request/response examples
- Implement basic API health checks
- Create testing utilities for API validation

## Acceptance Criteria

- [ ] All CRUD operations accessible via RESTful endpoints
- [ ] Authentication middleware protects appropriate endpoints
- [ ] Role-based access control enforces proper permissions
- [ ] Complex queries work correctly with filtering and pagination
- [ ] Error handling provides clear, actionable error messages
- [ ] Request validation prevents invalid data from entering system
- [ ] Concurrent access doesn't corrupt data files
- [ ] API responses follow consistent format standards
- [ ] All endpoints handle edge cases gracefully
- [ ] Session management works securely across requests

## Technical Implementation Guide

### API Route Structure

```typescript
// src/pages/api/auth/login.ts
import { NextApiRequest, NextApiResponse } from 'next';
import jwt from 'jsonwebtoken';
import { readJsonFile } from '../../../lib/storage';
import { Stakeholder, StakeholderSchema } from '../../../types/schemas';
import { withErrorHandling } from '../../../lib/errorHandler';

const JWT_SECRET = process.env.JWT_SECRET || 'default-secret';

async function loginHandler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const { email, password } = req.body;

  // In a real app, you'd validate password hash
  const stakeholders = await readJsonFile<Stakeholder>('stakeholders.json');
  const user = stakeholders.find(s => s.email === email);

  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  const token = jwt.sign(
    { userId: user.id, email: user.email, role: user.role },
    JWT_SECRET,
    { expiresIn: '24h' }
  );

  res.setHeader('Set-Cookie', `auth-token=${token}; HttpOnly; Path=/; Max-Age=86400`);
  res.status(200).json({
    success: true,
    user: { id: user.id, name: user.name, email: user.email, role: user.role }
  });
}

export default withErrorHandling(loginHandler);
```

```typescript
// src/pages/api/departments/index.ts
import { NextApiRequest, NextApiResponse } from 'next';
import { DataManager } from '../../../lib/dataOperations';
import { DepartmentSchema } from '../../../types/schemas';
import { withAuth } from '../../../lib/authMiddleware';
import { withErrorHandling } from '../../../lib/errorHandler';

async function departmentsHandler(req: NextApiRequest, res: NextApiResponse) {
  const dataManager = new DataManager();

  switch (req.method) {
    case 'GET':
      const departments = await dataManager.getDepartments();
      return res.status(200).json({ success: true, data: departments });

    case 'POST':
      const validation = DepartmentSchema.omit({ id: true, createdAt: true, updatedAt: true }).safeParse(req.body);

      if (!validation.success) {
        return res.status(400).json({
          error: 'Validation failed',
          details: validation.error.issues
        });
      }

      const newDepartment = await dataManager.createDepartment(validation.data);
      return res.status(201).json({ success: true, data: newDepartment });

    default:
      return res.status(405).json({ error: 'Method not allowed' });
  }
}

export default withAuth(withErrorHandling(departmentsHandler), ['writer']);
```

```typescript
// src/pages/api/departments/[id].ts
import { NextApiRequest, NextApiResponse } from 'next';
import { DataManager } from '../../../lib/dataOperations';
import { DepartmentSchema } from '../../../types/schemas';
import { withAuth } from '../../../lib/authMiddleware';
import { withErrorHandling } from '../../../lib/errorHandler';

async function departmentHandler(req: NextApiRequest, res: NextApiResponse) {
  const { id } = req.query;
  const dataManager = new DataManager();

  if (typeof id !== 'string') {
    return res.status(400).json({ error: 'Invalid department ID' });
  }

  switch (req.method) {
    case 'GET':
      const department = await dataManager.getDepartmentById(id);
      if (!department) {
        return res.status(404).json({ error: 'Department not found' });
      }
      return res.status(200).json({ success: true, data: department });

    case 'PUT':
      const validation = DepartmentSchema.omit({ id: true, createdAt: true, updatedAt: true }).partial().safeParse(req.body);

      if (!validation.success) {
        return res.status(400).json({
          error: 'Validation failed',
          details: validation.error.issues
        });
      }

      const updatedDepartment = await dataManager.updateDepartment(id, validation.data);
      return res.status(200).json({ success: true, data: updatedDepartment });

    case 'DELETE':
      await dataManager.deleteDepartment(id);
      return res.status(204).end();

    default:
      return res.status(405).json({ error: 'Method not allowed' });
  }
}

export default withAuth(withErrorHandling(departmentHandler), ['writer']);
```

### Authentication Middleware

```typescript
// src/lib/authMiddleware.ts
import { NextApiRequest, NextApiResponse } from 'next';
import jwt from 'jsonwebtoken';

const JWT_SECRET = process.env.JWT_SECRET || 'default-secret';

export interface AuthenticatedRequest extends NextApiRequest {
  user?: {
    userId: string;
    email: string;
    role: 'reader' | 'writer';
  };
}

export function withAuth(
  handler: (req: AuthenticatedRequest, res: NextApiResponse) => Promise<void>,
  allowedRoles: string[] = ['reader', 'writer']
) {
  return async (req: AuthenticatedRequest, res: NextApiResponse) => {
    try {
      const token = extractToken(req);

      if (!token) {
        return res.status(401).json({ error: 'Authentication required' });
      }

      const decoded = jwt.verify(token, JWT_SECRET) as any;
      req.user = {
        userId: decoded.userId,
        email: decoded.email,
        role: decoded.role,
      };

      if (!allowedRoles.includes(req.user.role)) {
        return res.status(403).json({ error: 'Insufficient permissions' });
      }

      return await handler(req, res);
    } catch (error) {
      return res.status(401).json({ error: 'Invalid token' });
    }
  };
}

function extractToken(req: NextApiRequest): string | null {
  // Check Authorization header
  const authHeader = req.headers.authorization;
  if (authHeader && authHeader.startsWith('Bearer ')) {
    return authHeader.substring(7);
  }

  // Check cookie
  const cookies = req.headers.cookie;
  if (cookies) {
    const match = cookies.match(/auth-token=([^;]+)/);
    if (match) {
      return match[1];
    }
  }

  return null;
}
```

### Complex API Operations

```typescript
// src/pages/api/release-notes/aggregated.ts
import { NextApiRequest, NextApiResponse } from 'next';
import { DataManager } from '../../../lib/dataOperations';
import { withAuth, AuthenticatedRequest } from '../../../lib/authMiddleware';
import { withErrorHandling } from '../../../lib/errorHandler';

async function aggregatedReleaseNotesHandler(req: AuthenticatedRequest, res: NextApiResponse) {
  if (req.method !== 'GET') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const dataManager = new DataManager();
  const { startDate, endDate, productIds, sinceLastVisit } = req.query;

  try {
    let releaseNotes;

    if (sinceLastVisit === 'true' && req.user) {
      // Get release notes since user's last visit
      releaseNotes = await dataManager.getReleaseNotesSinceLastVisit(req.user.userId);

      // Update user's last visit timestamp
      await dataManager.updateStakeholderLastVisit(req.user.userId);
    } else {
      // Get release notes by date range
      const start = startDate as string || new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString();
      const end = endDate as string || new Date().toISOString();

      releaseNotes = await dataManager.getReleaseNotesByDateRange(start, end);
    }

    // Filter by product IDs if specified
    if (productIds) {
      const productIdArray = Array.isArray(productIds) ? productIds : [productIds];
      releaseNotes = releaseNotes.filter(note =>
        productIdArray.includes(note.productId)
      );
    }

    // Group by product for easier frontend consumption
    const groupedByProduct = releaseNotes.reduce((acc, note) => {
      const productId = note.productId;
      if (!acc[productId]) {
        acc[productId] = {
          product: note.product,
          releaseNotes: []
        };
      }
      acc[productId].releaseNotes.push(note);
      return acc;
    }, {} as Record<string, any>);

    res.status(200).json({
      success: true,
      data: {
        releaseNotes,
        groupedByProduct: Object.values(groupedByProduct),
        totalCount: releaseNotes.length
      }
    });
  } catch (error) {
    throw error; // Let error handler middleware handle it
  }
}

export default withAuth(withErrorHandling(aggregatedReleaseNotesHandler));
```

### Error Handling Middleware

```typescript
// src/lib/errorHandler.ts
import { NextApiRequest, NextApiResponse } from 'next';

export interface ApiError extends Error {
  statusCode?: number;
  details?: any;
}

export function withErrorHandling(
  handler: (req: NextApiRequest, res: NextApiResponse) => Promise<void>
) {
  return async (req: NextApiRequest, res: NextApiResponse) => {
    try {
      await handler(req, res);
    } catch (error) {
      console.error('API Error:', error);

      if (error instanceof ApiError) {
        return res.status(error.statusCode || 500).json({
          error: error.message,
          details: error.details,
        });
      }

      if (error instanceof Error) {
        // Handle specific error types
        if (error.message.includes('not found')) {
          return res.status(404).json({ error: error.message });
        }

        if (error.message.includes('Invalid') || error.message.includes('validation')) {
          return res.status(400).json({ error: error.message });
        }

        if (error.message.includes('permission') || error.message.includes('access')) {
          return res.status(403).json({ error: error.message });
        }
      }

      // Generic server error
      return res.status(500).json({
        error: 'Internal server error',
        message: process.env.NODE_ENV === 'development' ? error.message : undefined
      });
    }
  };
}

export class ValidationError extends Error implements ApiError {
  statusCode = 400;
  details: any;

  constructor(message: string, details?: any) {
    super(message);
    this.name = 'ValidationError';
    this.details = details;
  }
}

export class NotFoundError extends Error implements ApiError {
  statusCode = 404;

  constructor(resource: string, id: string) {
    super(`${resource} with id ${id} not found`);
    this.name = 'NotFoundError';
  }
}

export class ConflictError extends Error implements ApiError {
  statusCode = 409;

  constructor(message: string) {
    super(message);
    this.name = 'ConflictError';
  }
}
```

### Data Persistence with File Locking

```typescript
// src/lib/fileLock.ts
import fs from 'fs/promises';
import path from 'path';

const LOCK_DIR = path.join(process.cwd(), 'data', '.locks');

export class FileLock {
  private lockPath: string;
  private acquired: boolean = false;

  constructor(fileName: string) {
    this.lockPath = path.join(LOCK_DIR, `${fileName}.lock`);
  }

  async acquire(timeout: number = 5000): Promise<void> {
    await this.ensureLockDirectory();

    const startTime = Date.now();

    while (Date.now() - startTime < timeout) {
      try {
        await fs.writeFile(this.lockPath, process.pid.toString(), { flag: 'wx' });
        this.acquired = true;
        return;
      } catch (error) {
        if ((error as NodeJS.ErrnoException).code !== 'EEXIST') {
          throw error;
        }
        // Lock exists, wait and retry
        await new Promise(resolve => setTimeout(resolve, 50));
      }
    }

    throw new Error(`Failed to acquire lock for ${this.lockPath} within ${timeout}ms`);
  }

  async release(): Promise<void> {
    if (!this.acquired) return;

    try {
      await fs.unlink(this.lockPath);
      this.acquired = false;
    } catch (error) {
      // Lock file may have been removed already
      this.acquired = false;
    }
  }

  private async ensureLockDirectory(): Promise<void> {
    try {
      await fs.access(LOCK_DIR);
    } catch {
      await fs.mkdir(LOCK_DIR, { recursive: true });
    }
  }
}

export async function withFileLock<T>(
  fileName: string,
  operation: () => Promise<T>
): Promise<T> {
  const lock = new FileLock(fileName);

  try {
    await lock.acquire();
    return await operation();
  } finally {
    await lock.release();
  }
}
```

## Dependency Mapping

### Prerequisites
- Completed Phase 2: Core data structure with validation and operations
- JWT library for authentication tokens
- Cookie parsing utilities
- File system access for lock management

### Inputs for Next Phase
- Complete RESTful API with all CRUD operations
- Working authentication system with role-based access
- Comprehensive error handling middleware
- Secure data persistence with concurrency protection
- API documentation and testing utilities

## Risk Assessment

### High Risk
- **Concurrent Data Access**: Multiple API calls may corrupt JSON files
  - *Mitigation*: Implement file locking system and atomic operations
- **Authentication Security**: Session management vulnerabilities
  - *Mitigation*: Use secure cookie settings, JWT best practices, and HTTPS

### Medium Risk
- **API Performance**: Large data files may cause slow responses
  - *Mitigation*: Implement pagination and response caching
- **Error Information Leakage**: Detailed errors may expose system internals
  - *Mitigation*: Sanitize error messages in production environment

### Low Risk
- **API Documentation Maintenance**: Documentation may become outdated
  - *Mitigation*: Generate documentation from code annotations

## Testing Requirements

### API Integration Tests
- [ ] All CRUD endpoints return correct responses
- [ ] Authentication middleware blocks unauthorized access
- [ ] Role-based access control works correctly
- [ ] Error handling returns appropriate status codes
- [ ] Complex queries filter and aggregate data correctly

### Security Tests
- [ ] JWT tokens are validated properly
- [ ] Unauthorized requests receive 401 responses
- [ ] Role restrictions are enforced consistently
- [ ] Session management prevents token abuse

### Concurrency Tests
- [ ] File locking prevents data corruption
- [ ] Multiple simultaneous requests complete successfully
- [ ] Atomic operations maintain data consistency

## Handoff Procedures

### Completion Checklist
- [ ] All API endpoints implemented and tested
- [ ] Authentication system fully functional
- [ ] Error handling comprehensive and secure
- [ ] File locking prevents data corruption
- [ ] API documentation complete and accurate
- [ ] All security measures implemented and tested

### Deliverables for Phase 4
1. **Complete API Layer**: All endpoints with full functionality
2. **Authentication System**: Secure session management with role-based access
3. **Error Handling**: Comprehensive error responses and logging
4. **Data Security**: File locking and atomic operations
5. **API Documentation**: Complete endpoint documentation with examples

### Documentation Requirements
- API endpoint documentation with request/response examples
- Authentication flow documentation
- Error handling guide with status codes
- Security implementation details
- Troubleshooting guide for common API issues

### Known Issues for Next Phase
- Frontend components need API integration
- UI state management requires authentication context
- Form validation needs to match API validation
- Loading states and error handling needed in UI

This phase provides a robust, secure API foundation that supports all the data operations needed by the frontend application while maintaining data integrity and security through comprehensive authentication and error handling.