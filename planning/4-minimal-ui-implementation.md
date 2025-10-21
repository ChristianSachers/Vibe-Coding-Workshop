# Phase 4: Minimal UI Implementation

## Phase Overview

This phase creates the core user interfaces for the Release Notes application, including the department writer interface for creating and managing release notes, the stakeholder dashboard for viewing subscribed updates, essential form components, and responsive navigation. The deliverables include functional UI components that integrate with the API layer, providing a complete user experience for both writers and readers with proper authentication flows and responsive design.

**Estimated Duration**: 4 hours
**Primary Objective**: Build functional, responsive user interfaces that provide core application functionality for both writer and reader user roles

## Detailed Task Breakdown

### Task 4.1: Layout & Navigation Components (45 minutes)
- Create responsive application layout with header, navigation, and content areas
- Implement authentication-aware navigation menu
- Add user profile dropdown with login/logout functionality
- Create breadcrumb navigation for complex page hierarchies

### Task 4.2: Authentication UI Components (60 minutes)
- Build login/logout forms with validation
- Create user session management components
- Implement route protection for authenticated pages
- Add role-based UI visibility controls

### Task 4.3: Department Writer Interface (90 minutes)
- Create release note creation and editing forms
- Implement rich text content editor with preview
- Add product and department selection components
- Create release note management dashboard with search and filtering

### Task 4.4: Stakeholder Dashboard Components (75 minutes)
- Build subscription management interface
- Create aggregated release notes view with filtering
- Implement "since last visit" functionality
- Add date range picker for historical views

### Task 4.5: Reusable UI Components (45 minutes)
- Create form input components with validation
- Build data table component with sorting and pagination
- Implement loading states and error handling components
- Create modal and notification components

### Task 4.6: Responsive Design & Polish (15 minutes)
- Ensure mobile responsiveness across all components
- Add consistent styling with Tailwind CSS
- Implement keyboard navigation and accessibility features
- Add loading animations and smooth transitions

## Acceptance Criteria

- [ ] Users can successfully log in and out of the application
- [ ] Navigation adapts based on user role (writer/reader)
- [ ] Writers can create, edit, and delete release notes
- [ ] Writers can select products and departments for release notes
- [ ] Stakeholders can view their subscribed products' release notes
- [ ] Date filtering works correctly for historical views
- [ ] "Since last visit" tracking shows new content accurately
- [ ] All forms include proper validation and error handling
- [ ] Loading states display during API calls
- [ ] Application is fully responsive on mobile and desktop
- [ ] All interactive elements are keyboard accessible

## Technical Implementation Guide

### Application Layout

```typescript
// src/components/layout/Layout.tsx
import { ReactNode, useEffect } from 'react';
import { useRouter } from 'next/router';
import { useAuth } from '../../lib/auth-context';
import Header from './Header';
import Navigation from './Navigation';
import LoadingSpinner from '../ui/LoadingSpinner';

interface LayoutProps {
  children: ReactNode;
  requireAuth?: boolean;
  allowedRoles?: string[];
}

export default function Layout({ children, requireAuth = false, allowedRoles = [] }: LayoutProps) {
  const { user, loading } = useAuth();
  const router = useRouter();

  useEffect(() => {
    if (!loading && requireAuth && !user) {
      router.push('/login');
    }

    if (user && allowedRoles.length > 0 && !allowedRoles.includes(user.role)) {
      router.push('/unauthorized');
    }
  }, [user, loading, requireAuth, allowedRoles, router]);

  if (loading) {
    return (
      <div className="min-h-screen flex items-center justify-center">
        <LoadingSpinner size="large" />
      </div>
    );
  }

  if (requireAuth && !user) {
    return null; // Will redirect in useEffect
  }

  return (
    <div className="min-h-screen bg-gray-50">
      <Header />
      <div className="flex">
        {user && <Navigation />}
        <main className={`flex-1 ${user ? 'ml-64' : ''} p-6`}>
          {children}
        </main>
      </div>
    </div>
  );
}
```

```typescript
// src/components/layout/Header.tsx
import { useState } from 'react';
import Link from 'next/link';
import { useAuth } from '../../lib/auth-context';
import UserMenu from './UserMenu';

export default function Header() {
  const { user } = useAuth();

  return (
    <header className="bg-white shadow-sm border-b border-gray-200">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between items-center h-16">
          <div className="flex items-center">
            <Link href="/" className="text-xl font-bold text-gray-900">
              Release Notes
            </Link>
          </div>

          <div className="flex items-center space-x-4">
            {user ? (
              <UserMenu user={user} />
            ) : (
              <div className="space-x-4">
                <Link href="/login" className="text-gray-600 hover:text-gray-900">
                  Login
                </Link>
              </div>
            )}
          </div>
        </div>
      </div>
    </header>
  );
}
```

### Authentication Components

```typescript
// src/components/auth/LoginForm.tsx
import { useState } from 'react';
import { useRouter } from 'next/router';
import { useAuth } from '../../lib/auth-context';
import Button from '../ui/Button';
import Input from '../ui/Input';
import Alert from '../ui/Alert';

export default function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  const { login } = useAuth();
  const router = useRouter();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      await login(email, password);
      router.push('/dashboard');
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Login failed');
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 py-12 px-4 sm:px-6 lg:px-8">
      <div className="max-w-md w-full space-y-8">
        <div>
          <h2 className="mt-6 text-center text-3xl font-extrabold text-gray-900">
            Sign in to your account
          </h2>
        </div>
        <form className="mt-8 space-y-6" onSubmit={handleSubmit}>
          {error && <Alert type="error" message={error} />}

          <div className="space-y-4">
            <Input
              label="Email address"
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              autoComplete="email"
            />
            <Input
              label="Password"
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
              autoComplete="current-password"
            />
          </div>

          <Button
            type="submit"
            className="w-full"
            loading={loading}
            disabled={loading}
          >
            Sign in
          </Button>
        </form>
      </div>
    </div>
  );
}
```

### Department Writer Interface

```typescript
// src/components/writer/ReleaseNoteForm.tsx
import { useState, useEffect } from 'react';
import { useRouter } from 'next/router';
import { useAuth } from '../../lib/auth-context';
import { Product, Department, ReleaseNote } from '../../types/schemas';
import Button from '../ui/Button';
import Input from '../ui/Input';
import TextArea from '../ui/TextArea';
import Select from '../ui/Select';
import Alert from '../ui/Alert';

interface ReleaseNoteFormProps {
  initialData?: Partial<ReleaseNote>;
  onSubmit: (data: Partial<ReleaseNote>) => Promise<void>;
}

export default function ReleaseNoteForm({ initialData, onSubmit }: ReleaseNoteFormProps) {
  const [formData, setFormData] = useState({
    title: initialData?.title || '',
    content: initialData?.content || '',
    productId: initialData?.productId || '',
    departmentId: initialData?.departmentId || '',
    version: initialData?.version || '',
    tags: initialData?.tags?.join(', ') || '',
  });

  const [products, setProducts] = useState<Product[]>([]);
  const [departments, setDepartments] = useState<Department[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  const { user } = useAuth();
  const router = useRouter();

  useEffect(() => {
    loadFormData();
  }, []);

  const loadFormData = async () => {
    try {
      const [productsRes, departmentsRes] = await Promise.all([
        fetch('/api/products'),
        fetch('/api/departments')
      ]);

      if (productsRes.ok && departmentsRes.ok) {
        const productsData = await productsRes.json();
        const departmentsData = await departmentsRes.json();
        setProducts(productsData.data);
        setDepartments(departmentsData.data);
      }
    } catch (err) {
      setError('Failed to load form data');
    }
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      const submitData = {
        ...formData,
        tags: formData.tags.split(',').map(tag => tag.trim()).filter(Boolean),
        authorId: user?.id,
      };

      await onSubmit(submitData);
      router.push('/writer/release-notes');
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to save release note');
    } finally {
      setLoading(false);
    }
  };

  const handleInputChange = (field: string, value: string) => {
    setFormData(prev => ({ ...prev, [field]: value }));
  };

  return (
    <div className="max-w-2xl mx-auto">
      <form onSubmit={handleSubmit} className="space-y-6">
        {error && <Alert type="error" message={error} />}

        <Input
          label="Title"
          value={formData.title}
          onChange={(e) => handleInputChange('title', e.target.value)}
          required
          maxLength={200}
        />

        <div className="grid grid-cols-2 gap-4">
          <Select
            label="Product"
            value={formData.productId}
            onChange={(e) => handleInputChange('productId', e.target.value)}
            required
          >
            <option value="">Select a product</option>
            {products.map(product => (
              <option key={product.id} value={product.id}>
                {product.name}
              </option>
            ))}
          </Select>

          <Select
            label="Department"
            value={formData.departmentId}
            onChange={(e) => handleInputChange('departmentId', e.target.value)}
            required
          >
            <option value="">Select a department</option>
            {departments.map(department => (
              <option key={department.id} value={department.id}>
                {department.name}
              </option>
            ))}
          </Select>
        </div>

        <TextArea
          label="Content"
          value={formData.content}
          onChange={(e) => handleInputChange('content', e.target.value)}
          required
          rows={10}
          placeholder="Describe the changes in this release..."
        />

        <div className="grid grid-cols-2 gap-4">
          <Input
            label="Version (optional)"
            value={formData.version}
            onChange={(e) => handleInputChange('version', e.target.value)}
            placeholder="e.g., 2.1.0"
          />

          <Input
            label="Tags (comma-separated)"
            value={formData.tags}
            onChange={(e) => handleInputChange('tags', e.target.value)}
            placeholder="e.g., feature, bugfix, security"
          />
        </div>

        <div className="flex justify-end space-x-4">
          <Button
            type="button"
            variant="secondary"
            onClick={() => router.back()}
          >
            Cancel
          </Button>
          <Button
            type="submit"
            loading={loading}
            disabled={loading}
          >
            {initialData ? 'Update' : 'Create'} Release Note
          </Button>
        </div>
      </form>
    </div>
  );
}
```

### Stakeholder Dashboard

```typescript
// src/components/dashboard/StakeholderDashboard.tsx
import { useState, useEffect } from 'react';
import { useAuth } from '../../lib/auth-context';
import { ReleaseNote, Product } from '../../types/schemas';
import DatePicker from '../ui/DatePicker';
import Button from '../ui/Button';
import ReleaseNoteCard from './ReleaseNoteCard';
import LoadingSpinner from '../ui/LoadingSpinner';
import Alert from '../ui/Alert';

export default function StakeholderDashboard() {
  const [releaseNotes, setReleaseNotes] = useState<(ReleaseNote & { product: Product })[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');
  const [viewMode, setViewMode] = useState<'recent' | 'since-visit' | 'date-range'>('recent');
  const [startDate, setStartDate] = useState('');
  const [endDate, setEndDate] = useState('');

  const { user } = useAuth();

  useEffect(() => {
    loadReleaseNotes();
  }, [viewMode, startDate, endDate]);

  const loadReleaseNotes = async () => {
    if (!user) return;

    setLoading(true);
    setError('');

    try {
      let url = '/api/release-notes/aggregated';
      const params = new URLSearchParams();

      switch (viewMode) {
        case 'since-visit':
          params.append('sinceLastVisit', 'true');
          break;
        case 'date-range':
          if (startDate) params.append('startDate', startDate);
          if (endDate) params.append('endDate', endDate);
          break;
        case 'recent':
        default:
          // Get last 30 days by default
          const thirtyDaysAgo = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString();
          params.append('startDate', thirtyDaysAgo);
          break;
      }

      // Filter by subscribed products
      const stakeholderRes = await fetch(`/api/stakeholders/${user.id}`);
      if (stakeholderRes.ok) {
        const stakeholderData = await stakeholderRes.json();
        stakeholderData.data.subscribedProductIds.forEach((productId: string) => {
          params.append('productIds', productId);
        });
      }

      if (params.toString()) {
        url += `?${params.toString()}`;
      }

      const response = await fetch(url);
      if (response.ok) {
        const data = await response.json();
        setReleaseNotes(data.data.releaseNotes || []);
      } else {
        throw new Error('Failed to load release notes');
      }
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to load release notes');
    } finally {
      setLoading(false);
    }
  };

  const handleViewModeChange = (mode: typeof viewMode) => {
    setViewMode(mode);
    if (mode !== 'date-range') {
      setStartDate('');
      setEndDate('');
    }
  };

  if (loading) {
    return (
      <div className="flex justify-center items-center h-64">
        <LoadingSpinner size="large" />
      </div>
    );
  }

  return (
    <div className="space-y-6">
      <div className="bg-white rounded-lg shadow p-6">
        <h1 className="text-2xl font-bold text-gray-900 mb-6">
          Release Notes Dashboard
        </h1>

        {error && <Alert type="error" message={error} className="mb-4" />}

        {/* View Mode Selector */}
        <div className="flex flex-wrap gap-2 mb-6">
          <Button
            variant={viewMode === 'recent' ? 'primary' : 'secondary'}
            onClick={() => handleViewModeChange('recent')}
          >
            Recent (30 days)
          </Button>
          <Button
            variant={viewMode === 'since-visit' ? 'primary' : 'secondary'}
            onClick={() => handleViewModeChange('since-visit')}
          >
            Since Last Visit
          </Button>
          <Button
            variant={viewMode === 'date-range' ? 'primary' : 'secondary'}
            onClick={() => handleViewModeChange('date-range')}
          >
            Date Range
          </Button>
        </div>

        {/* Date Range Picker */}
        {viewMode === 'date-range' && (
          <div className="grid grid-cols-2 gap-4 mb-6">
            <DatePicker
              label="Start Date"
              value={startDate}
              onChange={setStartDate}
            />
            <DatePicker
              label="End Date"
              value={endDate}
              onChange={setEndDate}
            />
          </div>
        )}
      </div>

      {/* Release Notes List */}
      <div className="space-y-4">
        {releaseNotes.length === 0 ? (
          <div className="bg-white rounded-lg shadow p-8 text-center">
            <p className="text-gray-500">No release notes found for the selected criteria.</p>
          </div>
        ) : (
          releaseNotes.map(note => (
            <ReleaseNoteCard key={note.id} releaseNote={note} />
          ))
        )}
      </div>
    </div>
  );
}
```

### Reusable UI Components

```typescript
// src/components/ui/Button.tsx
import { ReactNode, ButtonHTMLAttributes } from 'react';
import LoadingSpinner from './LoadingSpinner';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  children: ReactNode;
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
}

export default function Button({
  children,
  variant = 'primary',
  size = 'md',
  loading = false,
  disabled,
  className = '',
  ...props
}: ButtonProps) {
  const baseClasses = 'inline-flex items-center justify-center font-medium rounded-md focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed';

  const variantClasses = {
    primary: 'bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500',
    secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500',
    danger: 'bg-red-600 text-white hover:bg-red-700 focus:ring-red-500',
  };

  const sizeClasses = {
    sm: 'px-3 py-2 text-sm',
    md: 'px-4 py-2 text-sm',
    lg: 'px-6 py-3 text-base',
  };

  return (
    <button
      className={`${baseClasses} ${variantClasses[variant]} ${sizeClasses[size]} ${className}`}
      disabled={disabled || loading}
      {...props}
    >
      {loading && <LoadingSpinner size="sm" className="mr-2" />}
      {children}
    </button>
  );
}
```

```typescript
// src/components/ui/Input.tsx
import { InputHTMLAttributes } from 'react';

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  helperText?: string;
}

export default function Input({
  label,
  error,
  helperText,
  className = '',
  ...props
}: InputProps) {
  const inputClasses = `
    block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm
    placeholder-gray-400 focus:outline-none focus:ring-blue-500 focus:border-blue-500
    ${error ? 'border-red-300 focus:ring-red-500 focus:border-red-500' : ''}
    ${className}
  `;

  return (
    <div>
      {label && (
        <label className="block text-sm font-medium text-gray-700 mb-1">
          {label}
        </label>
      )}
      <input className={inputClasses} {...props} />
      {error && (
        <p className="mt-1 text-sm text-red-600">{error}</p>
      )}
      {helperText && !error && (
        <p className="mt-1 text-sm text-gray-500">{helperText}</p>
      )}
    </div>
  );
}
```

## Dependency Mapping

### Prerequisites
- Completed Phase 3: Functional API with authentication
- Tailwind CSS for styling
- React Hook Form for form management
- Authentication context provider

### Inputs for Next Phase
- Complete UI components for all user roles
- Responsive design across all screen sizes
- Integration with API layer for all data operations
- Authentication flows and protected routes
- Form validation and error handling

## Risk Assessment

### High Risk
- **API Integration Complexity**: UI state management with server data
  - *Mitigation*: Implement comprehensive error boundaries and loading states
- **Authentication State Management**: Session handling across components
  - *Mitigation*: Use React Context for global authentication state

### Medium Risk
- **Mobile Responsiveness**: Complex layouts may break on small screens
  - *Mitigation*: Test on multiple device sizes and use mobile-first design
- **Form Validation**: Client-side validation must match server-side rules
  - *Mitigation*: Share validation schemas between frontend and backend

### Low Risk
- **Component Reusability**: Components may need refactoring for reuse
  - *Mitigation*: Design components with flexibility and extensibility in mind

## Testing Requirements

### Component Tests
- [ ] All form components handle validation correctly
- [ ] Authentication flows work correctly
- [ ] Role-based UI visibility functions properly
- [ ] Loading states display during API calls
- [ ] Error handling shows appropriate messages

### Integration Tests
- [ ] API integration works correctly for all operations
- [ ] Authentication context provides correct user state
- [ ] Route protection prevents unauthorized access
- [ ] Form submissions result in correct API calls

### Accessibility Tests
- [ ] All interactive elements are keyboard accessible
- [ ] Screen reader compatibility verified
- [ ] Color contrast meets WCAG guidelines
- [ ] Focus management works correctly

## Handoff Procedures

### Completion Checklist
- [ ] All core UI components implemented and tested
- [ ] Authentication flows fully functional
- [ ] Writer interface allows full release note management
- [ ] Stakeholder dashboard shows aggregated data correctly
- [ ] Responsive design works on all screen sizes
- [ ] Accessibility requirements met

### Deliverables for Phase 5
1. **Complete UI Framework**: All components for user interactions
2. **Authentication Integration**: Secure user flows and state management
3. **Writer Interface**: Full release note creation and management
4. **Reader Dashboard**: Subscription and aggregated views
5. **Responsive Design**: Mobile and desktop compatibility

### Documentation Requirements
- Component usage documentation with examples
- Authentication flow documentation
- UI design system documentation
- Accessibility compliance documentation
- Browser compatibility information

### Known Issues for Next Phase
- Advanced features need implementation (subscriptions, filtering)
- Performance optimization may be needed for large datasets
- Additional validation and error handling required
- Testing coverage needs expansion

This phase provides a complete, functional user interface that enables both writers and readers to accomplish their core tasks while maintaining good user experience, accessibility, and responsive design principles.