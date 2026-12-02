# AI Assistant Instructions: Creating Models in `/src/feature/*/models`

## Purpose
This instruction guides AI assistants on how to create TypeScript interfaces and type definitions in the `/src/feature/*/models` directory according to the project's established patterns and conventions.

## Context
The `/src/feature/*/models` directory contains TypeScript interfaces and type definitions that represent data structures for a specific feature. These models define the shape of data used throughout the feature, including request/response payloads, entities, and business objects.

## Model Creation Process

### Step 1: Assess Model Suitability
Before creating a model in `/src/feature/*/models`, verify that it:
- Represents a data structure used within the feature
- Defines the shape of request/response payloads
- Represents an entity or business object in the domain
- Doesn't belong in the global `/src/models` directory

### Step 2: Check for Existing Models
- Search the `/src/feature/*/models` directory for similar models
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing models instead of creating new ones
- Check if the model already exists in external libraries

### Step 3: Determine Model Type
Models should be categorized as:
- Entity models (represent core business entities)
- Request/Response models (define API payload shapes)
- DTO models (Data Transfer Objects)
- Business logic models (represent complex business objects)

### Step 4: Model Implementation Requirements

#### 4.1 File Structure
- Use PascalCase for model file names: `userModel.ts`, `postModel.ts`, `orderModel.ts`
- Group related interfaces in the same file
- Export interfaces individually for tree-shaking
- Include proper TypeScript typing

#### 4.2 Model Template
```ts
// File: /src/feature/{feature-name}/models/{featureName}Model.ts
import {
  ApiResponse,
  ApiResponsePagination,
} from '@/models/globalResponseModel'

// Define request/response interfaces
export interface I{Entity} {
  id: string
  name: string
  createdAt: Date
  updatedAt: Date
  // other properties
}

export interface ICreate{Entity}Body {
  body: {
    name: string
    // other properties for creating an entity
  }
}

export interface IUpdate{Entity}Body {
  id?: string
  body: {
    name: string
    // other properties for updating an entity
  }
}

export interface IRes{Entity} {
  id: string
  name: string
  createdAt: Date
  updatedAt: Date
  // other properties
}

export interface IResList{Entity}
  extends ApiResponsePagination<IRes{Entity}[]> {}

export interface IResDetail{Entity} extends ApiResponse<IRes{Entity}> {}
```

#### 4.3 TypeScript Best Practices
- Use descriptive type annotations for all properties
- Leverage existing types from the project when possible
- Use consistent naming patterns: `I{Entity}`, `IRes{Entity}`, `ICreate{Entity}Body`
- Define clear return types using TypeScript interfaces or types
- Use optional properties with `?` when appropriate

### Step 5: Naming Conventions
- Use PascalCase for interface names: `IUser`, `IResUser`, `ICreateUserBody`
- Use consistent naming patterns: `I{Entity}`, `IRes{Entity}`, `ICreate{Entity}Body`, `IUpdate{Entity}Body`
- Use descriptive names that clearly indicate the model's purpose
- Follow consistent naming patterns with existing models
- Prefix interfaces with 'I' to distinguish them from classes

### Step 6: Documentation Standards
- Add JSDoc comments for complex interfaces
- Describe properties and their purposes
- Include examples when beneficial
- Document any special behaviors or constraints

### Step 7: Model Patterns to Follow

#### 7.1 Entity Model Pattern
```ts
// File: /src/feature/{feature-name}/models/{featureName}Model.ts
import {
  ApiResponse,
  ApiResponsePagination,
} from '@/models/globalResponseModel'

export interface I{Entity} {
  id: string
  name: string
  description?: string
  createdAt: Date
  updatedAt: Date
  // other properties
}
```

#### 7.2 Request Body Model Pattern
```ts
// Request bodies typically wrap the actual data in a 'body' property
export interface ICreate{Entity}Body {
  body: {
    name: string
    description?: string
    // other properties for creating an entity
  }
}

export interface IUpdate{Entity}Body {
  id?: string
  body: {
    name: string
    description?: string
    // other properties for updating an entity
  }
}
```

#### 7.3 Response Model Pattern
```ts
// Response models define the shape of API responses
export interface IRes{Entity} {
  id: string
  name: string
  description?: string
  createdAt: Date
  updatedAt: Date
  // other properties
}

export interface IResList{Entity}
  extends ApiResponsePagination<IRes{Entity}[]> {}

export interface IResDetail{Entity} extends ApiResponse<IRes{Entity}> {}
```

#### 7.4 Complex Model Pattern
```ts
// For complex models with nested structures
export interface IComplex{Entity} {
  id: string
  name: string
  metadata: {
    version: string
    author: string
    tags: string[]
  }
  relationships: {
    parentId?: string
    childrenIds: string[]
  }
  timestamps: {
    createdAt: Date
    updatedAt: Date
    publishedAt?: Date
  }
}
```

### Step 8: Common Model Categories

#### 8.1 Entity Models
- Represent core business entities: `IUser`, `IPost`, `IOrder`
- Define the shape of entities in the domain
- Include all properties of the entity

#### 8.2 Request Models
- Define API request payloads: `ICreateUserBody`, `IUpdatePostBody`
- Wrap data in a 'body' property for consistency
- Include validation requirements

#### 8.3 Response Models
- Define API response shapes: `IResUser`, `IResListPost`
- Extend global response interfaces when appropriate
- Include pagination information when needed

#### 8.4 DTO Models
- Data Transfer Objects for specific use cases: `IUserSummary`, `IOrderDetails`
- Contain only the data needed for specific operations
- May combine data from multiple entities

### Step 9: Type Safety Considerations
- Use strict typing for all properties
- Leverage TypeScript's type inference where appropriate
- Use union types for properties that can have multiple values
- Use mapped types for transforming existing types
- Consider using branded types for additional safety

### Step 10: Performance Considerations
- Keep models simple and focused
- Avoid overly complex nested structures
- Use Pick/Partial/Omit utility types when creating variations
- Consider using intersection types for combining models

### Step 11: Testing Considerations
- Create sample data that conforms to the model
- Validate that API responses match the defined models
- Test edge cases and optional properties
- Consider using type tests to validate model relationships

### Step 12: Quality Assurance
- Verify the model follows the established patterns
- Check that TypeScript interfaces are properly defined
- Ensure all properties are properly typed
- Confirm the model has a clear, single responsibility
- Test that the model handles edge cases appropriately

### Step 13: Integration
After creating the model:
- Import it in other files using: `import { I{Entity} } from '@/feature/{feature-name}/models/{featureName}Model'`
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid
- Creating models that are too specific to one use case
- Not using TypeScript for type safety
- Creating models with multiple responsibilities
- Not handling optional properties properly
- Creating models that don't align with API responses
- Not following consistent naming conventions
- Not leveraging existing global response models

## Reference Implementation
When implementing, always refer to existing models in `/src/feature/faq/models` for pattern consistency, particularly the `faqModel.ts` file which serves as a reference implementation.