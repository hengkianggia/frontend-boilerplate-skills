# AI Assistant Instructions: Creating Services in `/src/feature/*/services`

## Purpose
This instruction guides AI assistants on how to create API service functions in the `/src/feature/*/services` directory according to the project's established patterns and conventions.

## Context
The `/src/feature/*/services` directory contains API service functions that handle HTTP requests to backend endpoints. These services abstract the API communication layer and provide a clean interface for actions and other parts of the application to interact with the backend.

## Service Creation Process

### Step 1: Assess Service Suitability
Before creating a service in `/src/feature/*/services`, verify that it:
- Handles API communication for a specific feature
- Provides a clean interface for HTTP requests
- Follows the established patterns for request/response handling
- Doesn't belong in the global service layer

### Step 2: Check for Existing Services
- Search the `/src/feature/*/services` directory for similar services
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing services instead of creating new ones
- Check if the service already exists in external libraries

### Step 3: Determine Service Type
Services should be categorized as:
- CRUD services (handle create, read, update, delete operations)
- Query services (handle data fetching operations)
- Command services (handle data modification operations)
- Utility services (handle specific utility operations)

### Step 4: Service Implementation Requirements

#### 4.1 File Structure
- Use camelCase for service file names: `userService.ts`, `postService.ts`, `orderService.ts`
- Group related API functions in the same service object
- Export the service object as default export
- Import and use the global axios instance
- Include proper TypeScript typing

#### 4.2 Service Template
```ts
// File: /src/feature/{feature-name}/services/{featureName}Service.ts
import axiosInstance from '@/lib/axios'
import {
  ICreate{Entity}Body,
  IUpdate{Entity}Body,
  IRes{Entity},
  IResList{Entity},
  IResDetail{Entity},
} from '../models/{featureName}Model'
import { GlobalParams } from '@/models/globalResponseModel'

const {featureName}Service = {
  // GET requests
  getList: ({ params }: GlobalParams) =>
    axiosInstance
      .get<IResList{Entity}>(`/{feature-plural}`, { params })
      .then((res) => res.data),

  getById: ({ id }: { id: string }) =>
    axiosInstance
      .get<IResDetail{Entity}>(`/{feature-plural}/${id}`)
      .then((res) => res.data),

  // POST requests
  create: ({ body }: ICreate{Entity}Body) =>
    axiosInstance
      .post<IRes{Entity}>(`/{feature-plural}`, body)
      .then((res) => res.data),

  // PUT/PATCH requests
  update: ({ id, body }: IUpdate{Entity}Body) =>
    axiosInstance
      .put<IRes{Entity}>(`/{feature-plural}/${id}`, body)
      .then((res) => res.data),

  // DELETE requests
  delete: ({ id }: { id: string }) =>
    axiosInstance
      .delete(`/{feature-plural}/${id}`)
      .then((res) => res.data),
}

export default {featureName}Service
```

#### 4.3 TypeScript Best Practices
- Use descriptive type annotations for all parameters
- Leverage existing types from the project when possible
- Use consistent naming patterns for request/response types
- Define clear return types using TypeScript interfaces or types
- Use proper typing for axios responses

### Step 5: Naming Conventions
- Use camelCase for service names: `userService`, `postService`, `orderService`
- Use descriptive names that clearly indicate the service's purpose
- Follow consistent naming patterns with existing services
- Include the feature name in the service name when appropriate: `{featureName}Service`
- Use consistent method names: `getList`, `getById`, `create`, `update`, `delete`

### Step 6: Documentation Standards
- Add JSDoc comments for complex service methods
- Describe the purpose of the service
- Include examples when beneficial
- Document any special behaviors or constraints
- Mention the API endpoints being called

### Step 7: Service Patterns to Follow

#### 7.1 Basic CRUD Service Pattern
```ts
// File: /src/feature/{feature-name}/services/{featureName}Service.ts
import axiosInstance from '@/lib/axios'
import {
  ICreate{Entity}Body,
  IUpdate{Entity}Body,
  IRes{Entity},
  IResList{Entity},
  IResDetail{Entity},
} from '../models/{featureName}Model'
import { GlobalParams } from '@/models/globalResponseModel'

const {featureName}Service = {
  // List endpoint
  getList: ({ params }: GlobalParams) =>
    axiosInstance
      .get<IResList{Entity}>(`/{feature-plural}`, { params })
      .then((res) => res.data),

  // Detail endpoint
  getById: ({ id }: { id: string }) =>
    axiosInstance
      .get<IResDetail{Entity}>(`/{feature-plural}/${id}`)
      .then((res) => res.data),

  // Create endpoint
  create: ({ body }: ICreate{Entity}Body) =>
    axiosInstance
      .post<IRes{Entity}>(`/{feature-plural}`, body)
      .then((res) => res.data),

  // Update endpoint
  update: ({ id, body }: IUpdate{Entity}Body) =>
    axiosInstance
      .put<IRes{Entity}>(`/{feature-plural}/${id}`, body)
      .then((res) => res.data),

  // Delete endpoint
  delete: ({ id }: { id: string }) =>
    axiosInstance
      .delete(`/{feature-plural}/${id}`)
      .then((res) => res.data),
}

export default {featureName}Service
```

#### 7.2 Advanced Service Pattern with Custom Headers
```ts
// File: /src/feature/{feature-name}/services/{featureName}Service.ts
import axiosInstance from '@/lib/axios'
import {
  ICreate{Entity}Body,
  IUpdate{Entity}Body,
  IRes{Entity},
  IResList{Entity},
  IResDetail{Entity},
} from '../models/{featureName}Model'
import { GlobalParams } from '@/models/globalResponseModel'

const {featureName}Service = {
  // Custom endpoint with specific headers
  uploadFile: ({ file, customHeaders }: { file: File, customHeaders?: Record<string, string> }) => {
    const formData = new FormData()
    formData.append('file', file)

    return axiosInstance
      .post<IRes{Entity}>(`/{feature-plural}/upload`, formData, {
        headers: {
          'Content-Type': 'multipart/form-data',
          ...customHeaders,
        },
      })
      .then((res) => res.data)
  },

  // Endpoint with query parameters
  search: ({ query, filters }: { query: string, filters?: Record<string, any> }) =>
    axiosInstance
      .get<IResList{Entity}>(`/{feature-plural}/search`, {
        params: {
          q: query,
          ...filters,
        },
      })
      .then((res) => res.data),

  // Bulk operations
  bulkUpdate: ({ ids, updates }: { ids: string[], updates: Partial<IUpdate{Entity}Body['body']> }) =>
    axiosInstance
      .patch<IResList{Entity}>(`/{feature-plural}/bulk`, {
        ids,
        updates,
      })
      .then((res) => res.data),
}

export default {featureName}Service
```

#### 7.3 Service with Error Handling
```ts
// File: /src/feature/{feature-name}/services/{featureName}Service.ts
import axiosInstance from '@/lib/axios'
import {
  ICreate{Entity}Body,
  IUpdate{Entity}Body,
  IRes{Entity},
  IResList{Entity},
  IResDetail{Entity},
} from '../models/{featureName}Model'
import { GlobalParams } from '@/models/globalResponseModel'

const {featureName}Service = {
  // Standard CRUD operations with error handling
  getList: async ({ params }: GlobalParams) => {
    try {
      const response = await axiosInstance.get<IResList{Entity}>(`/{feature-plural}`, { params })
      return response.data
    } catch (error) {
      console.error('Error fetching list:', error)
      throw error
    }
  },

  create: async ({ body }: ICreate{Entity}Body) => {
    try {
      const response = await axiosInstance.post<IRes{Entity}>(`/{feature-plural}`, body)
      return response.data
    } catch (error) {
      console.error('Error creating entity:', error)
      throw error
    }
  },
}

export default {featureName}Service
```

### Step 8: Common Service Categories

#### 8.1 CRUD Services
- Handle create, read, update, delete operations: `userService`, `postService`
- Include standard HTTP methods
- Follow RESTful API patterns

#### 8.2 Query Services
- Handle data fetching operations: `searchService`, `filterService`
- Include complex query parameters
- Handle pagination and sorting

#### 8.3 Command Services
- Handle data modification operations: `uploadService`, `processService`
- Include file uploads or complex operations
- Handle specific business logic

#### 8.4 Utility Services
- Handle specific utility operations: `notificationService`, `analyticsService`
- Include specialized functionality
- Handle cross-cutting concerns

### Step 9: API Communication Considerations
- Always use the global axios instance from `@/lib/axios`
- Handle request/response interceptors properly
- Include proper error handling
- Use appropriate HTTP methods
- Follow RESTful API conventions
- Include proper request/response typing

### Step 10: Performance Considerations
- Use appropriate caching strategies
- Implement request/response compression if needed
- Consider using axios interceptors for common operations
- Optimize for minimal data transfer

### Step 11: Security Considerations
- Never expose sensitive information in service functions
- Use proper authentication headers when required
- Validate and sanitize input data
- Follow security best practices for API communication

### Step 12: Testing Considerations
- Create mock services for testing
- Test error handling scenarios
- Verify proper typing and validation
- Test with various input scenarios

### Step 13: Quality Assurance
- Verify the service follows the established patterns
- Check that TypeScript interfaces are properly used
- Ensure all API endpoints are correctly mapped
- Confirm the service has a clear, single responsibility
- Test that the service handles edge cases appropriately

### Step 14: Integration
After creating the service:
- Import it in actions using: `import {featureName}Service from '@/feature/{feature-name}/services/{featureName}Service'`
- Use with React Query mutations and queries
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid
- Not using the global axios instance
- Creating services that are too broad or too specific
- Not providing proper TypeScript typing
- Creating services with multiple responsibilities
- Not handling errors properly
- Not following consistent naming conventions
- Exposing sensitive information in service functions

## Reference Implementation
When implementing, always refer to existing services in `/src/feature/faq/services` for pattern consistency, particularly the `faqService.ts` file which serves as a reference implementation.