# AI Assistant Instructions: Creating New Features in `/src/feature`

## Purpose

This instruction guides AI assistants on how to create new features in the `/src/feature` directory according to the project's established patterns and conventions, following the feature-based architecture.

## Context

The `/src/feature` directory contains feature-based modules that follow a consistent structure with dedicated subdirectories for different concerns. Each feature should be self-contained and follow the same architectural patterns.

## Feature Creation Process

### Step 1: Assess Feature Suitability

Before creating a new feature in `/src/feature`, verify that:

- The functionality represents a cohesive business domain
- It has related components, services, and data models
- It can be logically separated from other features
- It follows the feature-based architecture pattern

### Step 2: Plan Feature Structure

Plan the feature directory structure following the established pattern:

```
/src/feature/{feature-name}/
├── actions/          # React Query mutations/queries
├── components/       # Feature-specific components
├── constants/        # Feature constants & Table ColumnDef hooks (e.g. {entity}Columns.tsx)
├── container/        # Container components (when needed)
├── hooks/            # Custom hooks for the feature
├── models/           # TypeScript interfaces/types
├── schema/           # Validation schemas (Zod)
├── services/         # API service functions (omitting /api/v1 prefix)
├── view/             # View components
└── lib/              # Feature-specific utilities (if needed)
```

### Step 3: Create Feature Directory Structure

Create the complete directory structure for the new feature:

```bash
mkdir -p src/feature/{feature-name}/{actions,components,constants,container,hooks,models,schema,services,view,lib}
```

### Step 4: Feature Implementation Requirements

#### 4.1 Naming Conventions

- Use kebab-case for feature directory names: `user-management`, `product-catalog`
- Use PascalCase for component and hook names: `UserForm`, `useUserForm`
- Use camelCase for service and action functions: `userService`, `useGetUser`
- Use descriptive names that clearly indicate the feature's purpose

#### 4.2 TypeScript Best Practices

- Define clear interfaces in the `models` directory
- Use consistent naming: `I{Entity}{Action}` for request/response types
- Leverage Zod for validation schemas in the `schema` directory
- Use proper typing for all React Query hooks

### Step 5: Models Implementation (in `/models`)

Create TypeScript interfaces for all data structures:

```ts
// In /src/feature/{feature-name}/models/{featureName}Model.ts
import {
  ApiResponse,
  ApiResponsePagination,
} from '@/models/globalResponseModel'

// Define request/response interfaces
export interface I{Entity} {
  id: string
  name: string
  // other properties
}

export interface ICreate{Entity}Body {
  // properties for creating an entity
}

export interface IEdit{Entity}Body {
  // properties for editing an entity
}

export interface IRes{Entity} {
  // response structure
}
```

### Step 6: Schema Implementation (in `/schema`)

Create Zod validation schemas:

```ts
// In /src/feature/{feature-name}/schema/{entity}Schema.ts
import { z } from 'zod'

export const {entity}Schema = z.object({
  name: z.string().min(1, 'Name is required'),
  // other validations
})

export type {entity}FormData = z.infer<typeof {entity}Schema>
```

### Step 7: Services Implementation (in `/services`)

Create API service functions:

```ts
// In /src/feature/{feature-name}/services/{featureName}Service.ts
import axiosInstance from '@/lib/axios'
import {
  ICreate{Entity}Body,
  IEdit{Entity}Body,
  IRes{Entity},
  IResList{Entity},
} from '../models/{featureName}Model'

const {featureName}Service = {
  getList: (params: any) =>
    axiosInstance.get<IResList{Entity}>(`/{feature-plural}`, { params }).then(res => res.data),

  getById: (id: string) =>
    axiosInstance.get<IRes{Entity}>(`/{feature-plural}/${id}`).then(res => res.data),

  create: (data: ICreate{Entity}Body) =>
    axiosInstance.post<IRes{Entity}>(`/{feature-plural}`, data).then(res => res.data),

  update: (id: string, data: IEdit{Entity}Body) =>
    axiosInstance.put<IRes{Entity}>(`/{feature-plural}/${id}`, data).then(res => res.data),

  delete: (id: string) =>
    axiosInstance.delete(`/{feature-plural}/${id}`).then(res => res.data),
}

export default {featureName}Service
```

### Step 8: Actions Implementation (in `/actions`)

Create React Query hooks using `useGetQueryParams` from `@/lib/paramsHelper` for query parameter extraction with auto-debounced search:

```ts
// In /src/feature/{feature-name}/actions/useGet{Entity}.ts
import { useQuery, keepPreviousData } from '@tanstack/react-query'
import { useGetQueryParams } from '@/lib/paramsHelper'
import {featureName}Service from '../services/{featureName}Service'

export function useGet{Entity}({ size }: { size?: number } = {}) {
  const queryParams = useGetQueryParams({
    page: '{entity}PaginationPage',
    search: 'filter{Entity}Search',
    sort: '{entity}Sort',
  })

  const params: Record<string, unknown> = { ...queryParams }

  if (size) {
    params.size = String(size)
  }

  const query = useQuery({
    queryKey: ['get-{entity}', params],
    queryFn: () => {featureName}Service.getList({ params }),
    placeholderData: keepPreviousData,
  })

  return query
}

// In /src/feature/{feature-name}/actions/useCreate{Entity}.ts
import { useMutation } from '@tanstack/react-query'
import {featureName}Service from '../services/{featureName}Service'
import { useGet{Entity} } from './useGet{Entity}'

const useCreate{Entity} = () => {
  const { refetch } = useGet{Entity}()

  return useMutation({
    mutationKey: ['create-{entity}'],
    mutationFn: ({ body }: { body: ICreate{Entity}Body }) =>
      {featureName}Service.create({ body }),
    onSuccess: (data) => {
      refetch()
      console.log('Create {entity} success:', data)
    },
    onError: (error: any) => {
      console.error('Create {entity} failed:', error)
    },
  })
}
```

**Key `useGetQueryParams` benefits:**
- Auto-debounces `search` and `q` values (500ms)
- Maps frontend URL query keys to backend param keys via `customMapping`
- Single source of truth for query parameter extraction
- Consistent pattern across all features

### Step 9: Hooks Implementation (in `/hooks`)

Create custom React hooks for form handling and business logic:

```ts
// In /src/feature/{feature-name}/hooks/use{Entity}Form.ts
'use client'

import { zodResolver } from '@hookform/resolvers/zod'
import { useForm } from 'react-hook-form'
import { useEffect, useState } from 'react'
import { toast } from 'sonner'
import { {entity}Schema } from '../schema/{entity}Schema'
import { {Entity}FormData } from '../schema/{entity}Schema'

export const use{Entity}Form = (onSuccessCallback?: () => void) => {
  const [isPending, setIsPending] = useState(false)

  const form = useForm<{Entity}FormData>({
    resolver: zodResolver({entity}Schema),
    defaultValues: {
      name: '',
      // other default values
    },
  })

  const onSubmit = async (data: {Entity}FormData) => {
    setIsPending(true)
    try {
      // Submit logic
      if (onSuccessCallback) {
        onSuccessCallback()
      }
      toast.success('Success message')
    } catch (error: any) {
      toast.error(error.message || 'An error occurred')
    } finally {
      setIsPending(false)
    }
  }

  return {
    form,
    onSubmit: form.handleSubmit(onSubmit),
    isPending,
  }
}
```

### Step 10: Components Implementation (in `/components`)

Create reusable feature-specific components:

```tsx
// In /src/feature/{feature-name}/components/{ComponentName}.tsx
'use client'

 
import { cn } from '@/lib/utils'
// Import other necessary components

interface {ComponentName}Props {
  // Define props
  className?: string
}

const {ComponentName} = ({ className, ...props }: {ComponentName}Props) => {
  return (
    // Use Tailwind v4 utilities and custom theme tokens (from @theme in globals.css)
    <div className={cn('base-classes', className)}>
      {/* Component implementation */}
    </div>
  )
}

export default {ComponentName}
```

### Step 11: View Implementation (in `/view`)

Create the main view component that orchestrates the feature page and acts as the entry point from Next.js App Router (`src/app/**/page.tsx`). Refer to `AI_VIEW_GUIDE.md` for complete patterns and standards.

```tsx
// In /src/feature/{feature-name}/view/{FeatureName}View.tsx
"use client"

import { {Entity}Container } from '../container'
import { cn } from '@/lib/utils'

export interface {FeatureName}ViewProps {
  className?: string
}

export function {FeatureName}View({ className }: {FeatureName}ViewProps) {
  return (
    <div className={cn("mx-auto flex w-full flex-col items-start gap-4", className)}>
      <div className="flex w-full min-w-0 flex-1 flex-col">
        <{Entity}Container />
      </div>
    </div>
  )
}

export default {FeatureName}View
```

### Step 12: Container Implementation (in `/container`, when needed)

Create container components that orchestrate multiple sub-components:

```tsx
// In /src/feature/{feature-name}/container/{ContainerName}.tsx
import {ComponentName} from '../components/{ComponentName}'
import {ListComponent} from '../components/ListComponent'

const {ContainerName} = () => {
  return (
    <div className="space-y-4">
      <{ComponentName} />
      <ListComponent />
    </div>
  )
}

export default {ContainerName}
```

### Step 13: Common Feature Patterns

#### 13.1 CRUD Operations Pattern

Most features follow a standard CRUD pattern with:

- `useGetList{Entity}` - Fetch list of entities
- `useGet{Entity}Detail` - Fetch single entity
- `useCreate{Entity}` - Create new entity (with dialog/modal form)
- `useEdit{Entity}` - Update existing entity (with dialog/modal form)
- `useDelete{Entity}` - Delete entity (with confirmation modal in list actions, **not** inside the edit dialog)

#### 13.2 Form Handling Pattern

Forms typically use react-hook-form with Zod validation:

- Schema defined in `/schema`
- Form hook in `/hooks`
- Form component in `/components`

#### 13.3 Table/List Pattern

Lists often use TanStack Table with pagination:

- Data fetching with React Query via `useGetQueryParams` from `@/lib/paramsHelper`
- Sorting and filtering via URL params (auto-debounced search)
- Pagination controls via `GlobalTable` component

**Actions column pattern:** Tempatkan semua aksi (detail, edit, delete) dalam satu kolom `actions` yang sejajar, bukan di dalam dialog edit. Detail menggunakan `Link` dengan ikon, edit menggunakan `DialogEdit{Entity}`, dan delete menggunakan `DialogDelete{Entity}`.

```tsx
// In List{Entity}.tsx — actions column
{
  id: 'actions',
  header: 'Actions',
  cell: ({ row }) => (
    <div className="flex items-center gap-2">
      <Link href={`/path/${row.original.id}`} className="...">
        <Eye className="h-4 w-4" />
      </Link>
      <DialogEdit{Entity} data={row.original} />
      <DialogDelete{Entity}
        id={String(row.original.id)}
        title={row.original.name}
      />
    </div>
  ),
}
```

#### 13.4 Filter Component Pattern

Filter components should be standalone reusable components that manage URL state via `nuqs`. Follow this pattern:

```tsx
// In /src/feature/{feature-name}/components/{entity}/Filter{Entity}.tsx
'use client'

import { useQueryState } from 'nuqs'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { useGet{Source} } from '../../actions/{source}/useGet{Source}'

interface Filter{Entity}Props {
  filterName?: string
}

const Filter{Entity} = ({ filterName = '{filterParam}' }: Filter{Entity}Props) => {
  const [{filterName}, set{FilterName}] = useQueryState(filterName, {
    defaultValue: '',
    parse: (value) => value || '',
  })
  const [, set{PageName}] = useQueryState('{pageParam}', {
    defaultValue: '1',
    parse: (value) => value || '1',
  })

  const { data, isLoading } = useGet{Source}()

  const items = data?.data || []

  const handleValueChange = (newValue: string) => {
    set{FilterName}(newValue === 'all' ? null : newValue)
    set{PageName}(null)  // reset page when filter changes
  }

  return (
    <div className="w-full">
      <Select value={filterValue || 'all'} onValueChange={handleValueChange}>
        <SelectTrigger>
          <SelectValue placeholder="Filter by ..." />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="all">All</SelectItem>
          {isLoading ? (
            <SelectItem value="loading" disabled>Loading...</SelectItem>
          ) : (
            items.map((item) => (
              <SelectItem key={item.id} value={String(item.id)}>
                {item.name || `ID ${item.id}`}
              </SelectItem>
            ))
          )}
        </SelectContent>
      </Select>
    </div>
  )
}

export default Filter{Entity}
```

**Key rules:**
- Accept `filterName` prop for reusability (default to the query param name)
- Always reset the pagination page to `null` when filter changes
- Handle loading state with a disabled `<SelectItem>`
- Use `parse: (value) => value || ''` for `useQueryState` to handle empty values
- The list action (`useGetList{Entity}`) reads the filter from URL automatically via `useGetQueryParams`

#### 13.5 Container Layout Pattern

Containers should use the global `container-wrap` CSS class defined in `globals.css`:

```tsx
// In /src/feature/{feature-name}/container/{Entity}Container.tsx
import DialogCreate{Entity} from '../components/{entity}/DialogCreate{Entity}'
import Filter{Entity} from '../components/{entity}/Filter{Entity}'
import List{Entity} from '../components/{entity}/List{Entity}'

const {Entity}Container = () => {
  return (
    <div className="container-wrap">
      <DialogCreate{Entity} />
      <Filter{Entity} />
      <List{Entity} />
    </div>
  )
}

export default {Entity}Container
```

Reference: `src/feature/voucher-batch/container/VoucherContainer.tsx` and `src/feature/voucher-batch/components/voucher/FilterClient.tsx`

#### 13.6 Delete Confirmation Modal Pattern

Delete harus diletakkan di list actions column (sejajar dengan edit dan detail), **bukan** di dalam dialog edit. Setiap delete wajib memiliki modal konfirmasi yang menyebutkan nama/judul item yang akan dihapus.

```tsx
// In /src/feature/{feature-name}/components/{entity}/DialogDelete{Entity}.tsx
'use client'

import { useState } from 'react'
import { Button } from '@/components/ui/button'
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from '@/components/ui/dialog'
import { Trash } from 'lucide-react'
import useDelete{Entity} from '../../hooks/videos/useDelete{Entity}'

const DialogDelete{Entity} = ({
  id,
  title,
  onSuccess,
}: {
  id: string
  title: string
  onSuccess?: () => void
}) => {
  const [open, setOpen] = useState(false)
  const { handleDelete, isPending } = useDelete{Entity}({
    id,
    onSuccess: () => {
      setOpen(false)
      onSuccess?.()
    },
  })

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>
        <Button type="button" variant="destructive" size="sm">
          <Trash className="h-4 w-4" />
        </Button>
      </DialogTrigger>
      <DialogContent className="sm:max-w-md">
        <DialogHeader>
          <DialogTitle>Konfirmasi Hapus {Entity}</DialogTitle>
          <DialogDescription>
            Apakah Anda yakin ingin menghapus{' '}
            <span className="font-semibold text-slate-800">
              &quot;{title}&quot;
            </span>
            ? Tindakan ini tidak dapat dibatalkan.
          </DialogDescription>
        </DialogHeader>
        <DialogFooter>
          <Button
            type="button"
            variant="outline"
            onClick={() => setOpen(false)}
            disabled={isPending}
          >
            Batal
          </Button>
          <Button
            type="button"
            variant="destructive"
            onClick={handleDelete}
            disabled={isPending}
          >
            {isPending ? 'Menghapus...' : 'Ya, Hapus'}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}

export default DialogDelete{Entity}
```

**Key rules:**
- Delete button dan modal adalah satu komponen (`DialogDelete{Entity}`)
- Modal wajib menyebutkan nama/judul spesifik item yang akan dihapus (prop `title`)
- `title` diambil dari field nama utama item (mis. `name_id`, `title`, `name`)
- Setelah berhasil hapus, modal otomatis tertutup (`setOpen(false)`)
- Tombol delete di-trigger menggunakan `variant="destructive"`, `size="sm"`, dan ikon `<Trash className="h-4 w-4" />` dari `lucide-react`
- Gunakan bahasa Indonesia untuk teks konfirmasi

### Step 14: Quality Assurance

- Verify the feature follows the established directory structure
- Check that TypeScript interfaces are properly defined
- Ensure all API calls use the axios instance from `@/lib/axios`
- Confirm list actions use `useGetQueryParams` from `@/lib/paramsHelper` for query params
- Confirm React Query hooks are properly implemented with `keepPreviousData` for lists
- Test that form validation works correctly
- Verify error handling is implemented

### Step 15: Integration

After creating the feature:

- Import and use components in the appropriate pages
- Connect to the application routing
- Update documentation if necessary

## Common Mistakes to Avoid

- Not following the established directory structure
- Mixing concerns (putting API calls in components instead of services)
- Not using proper TypeScript typing
- Forgetting to invalidate queries after mutations
- Not handling loading/error states properly
- Creating components that are too tightly coupled to specific business logic
- Manually parsing `useSearchParams` in list actions — always use `useGetQueryParams` from `@/lib/paramsHelper` instead
- Menempatkan tombol delete di dalam dialog edit — delete harus berada di list actions column sejajar dengan edit dan detail
- Membuat delete tanpa modal konfirmasi — setiap delete wajib memiliki modal yang menyebutkan item spesifik yang akan dihapus

## Reference Implementation

When implementing, always refer to existing features in `/src/feature` for pattern consistency, particularly the `faq` or `blog` features which serve as comprehensive reference implementations.
