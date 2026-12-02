# AI Assistant Instructions: Creating Schemas in `/src/feature/*/schema`

## Purpose
This instruction guides AI assistants on how to create Zod validation schemas in the `/src/feature/*/schema` directory according to the project's established patterns and conventions.

## Context
The `/src/feature/*/schema` directory contains Zod validation schemas that define the shape and validation rules for form data and API payloads within a specific feature. These schemas are used with react-hook-form for form validation and ensure data integrity.

## Schema Creation Process

### Step 1: Assess Schema Suitability
Before creating a schema in `/src/feature/*/schema`, verify that it:
- Defines validation rules for form data or API payloads within the feature
- Represents a specific data structure that needs validation
- Will be used with react-hook-form or for API payload validation
- Doesn't belong in the global validation layer

### Step 2: Check for Existing Schemas
- Search the `/src/feature/*/schema` directory for similar schemas
- Look for existing patterns and reuse where appropriate
- Consider extending or modifying existing schemas instead of creating new ones
- Check if the schema already exists in external libraries

### Step 3: Determine Schema Type
Schemas should be categorized as:
- Form schemas (validate form inputs)
- Request schemas (validate API request payloads)
- Complex object schemas (validate nested structures)
- Conditional schemas (validate based on certain conditions)

### Step 4: Schema Implementation Requirements

#### 4.1 File Structure
- Use camelCase for schema file names: `userSchema.ts`, `postSchema.ts`, `formSchema.ts`
- Group related schemas in the same file when they're closely related
- Export schemas individually for tree-shaking
- Export the inferred TypeScript type alongside the schema
- Include proper TypeScript typing

#### 4.2 Schema Template
```ts
// File: /src/feature/{feature-name}/schema/{entity}Schema.ts
import { z } from 'zod'

export const {entity}Schema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Must be a valid email'),
  age: z.number().min(18, 'Must be at least 18 years old'),
  // Add other fields with appropriate validation
})

export type {Entity}FormData = z.infer<typeof {entity}Schema>
```

#### 4.3 TypeScript Best Practices
- Always export the inferred type alongside the schema
- Use descriptive type annotations for all properties
- Leverage existing types from the project when possible
- Use consistent naming patterns: `{entity}Schema` and `{Entity}FormData`
- Define clear return types using TypeScript interfaces or types

### Step 5: Naming Conventions
- Use camelCase for schema names: `userSchema`, `postFormSchema`, `registrationSchema`
- Use PascalCase for inferred types: `UserFormData`, `PostFormData`, `RegistrationFormData`
- Use descriptive names that clearly indicate the schema's purpose
- Follow consistent naming patterns with existing schemas
- Include the entity or form name in the schema name when appropriate: `{entity}Schema`

### Step 6: Documentation Standards
- Add JSDoc comments for complex schemas
- Describe the purpose of the schema
- Include examples when beneficial
- Document any special validation rules or constraints

### Step 7: Schema Patterns to Follow

#### 7.1 Basic Form Schema Pattern
```ts
// File: /src/feature/{feature-name}/schema/{entity}Schema.ts
import { z } from 'zod'

export const {entity}Schema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Must be a valid email'),
  description: z.string().optional(),
  isActive: z.boolean().default(false),
})

export type {Entity}FormData = z.infer<typeof {entity}Schema>
```

#### 7.2 Advanced Validation Schema Pattern
```ts
// File: /src/feature/{feature-name}/schema/{entity}Schema.ts
import { z } from 'zod'

export const {entity}Schema = z.object({
  title: z
    .string()
    .min(5, 'Title must be at least 5 characters')
    .max(100, 'Title must be at most 100 characters'),
  content: z
    .string()
    .min(10, 'Content must be at least 10 characters')
    .max(10000, 'Content must be at most 10000 characters'),
  tags: z.array(z.string()).min(1, 'At least one tag is required'),
  publishDate: z
    .string()
    .datetime({ message: 'Must be a valid datetime' })
    .optional(),
  rating: z
    .number()
    .min(1, 'Rating must be at least 1')
    .max(5, 'Rating must be at most 5')
    .optional()
    .transform((val) => val ?? 0),
})

export type {Entity}FormData = z.infer<typeof {entity}Schema>
```

#### 7.3 Conditional Schema Pattern
```ts
// File: /src/feature/{feature-name}/schema/{entity}Schema.ts
import { z } from 'zod'

export const {entity}Schema = z.object({
  type: z.enum(['basic', 'premium', 'enterprise']),
  name: z.string().min(1, 'Name is required'),
  // Conditional validation based on type
}).superRefine((val, ctx) => {
  if (val.type === 'premium' && val.name.length < 10) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      message: 'Premium accounts require a longer name',
      path: ['name'],
    })
  }
})

export type {Entity}FormData = z.infer<typeof {entity}Schema>
```

#### 7.4 Nested Object Schema Pattern
```ts
// File: /src/feature/{feature-name}/schema/{entity}Schema.ts
import { z } from 'zod'

const addressSchema = z.object({
  street: z.string().min(1, 'Street is required'),
  city: z.string().min(1, 'City is required'),
  zipCode: z.string().regex(/^\d{5}$/, 'Zip code must be 5 digits'),
})

export const {entity}Schema = z.object({
  name: z.string().min(1, 'Name is required'),
  contact: z.object({
    email: z.string().email('Must be a valid email'),
    phone: z.string().regex(/^[\+]?[1-9][\d]{0,15}$/, 'Must be a valid phone number'),
  }),
  addresses: z.array(addressSchema).min(1, 'At least one address is required'),
})

export type {Entity}FormData = z.infer<typeof {entity}Schema>
```

### Step 8: Common Schema Categories

#### 8.1 Form Schemas
- Validate form inputs: `userFormSchema`, `registrationSchema`
- Include client-side validation rules
- Match the form fields structure

#### 8.2 Request Schemas
- Validate API request payloads: `createUserSchema`, `updatePostSchema`
- Define the shape of data sent to the API
- Include all required validation for API endpoints

#### 8.3 Complex Object Schemas
- Validate nested structures: `nestedFormSchema`, `complexEntitySchema`
- Handle arrays and nested objects
- Include complex validation logic

#### 8.4 Conditional Schemas
- Validate based on certain conditions: `conditionalSchema`, `dynamicSchema`
- Use superRefine for complex conditional logic
- Handle dependent fields validation

### Step 9: Validation Considerations
- Use appropriate Zod methods for validation (min, max, email, regex, etc.)
- Provide clear error messages for each validation rule
- Consider using transforms for data normalization
- Use refinements for complex validation logic
- Leverage Zod's built-in validators when possible

### Step 10: Performance Considerations
- Keep schemas simple and focused
- Avoid overly complex nested validations
- Use lazy schemas for recursive structures
- Consider schema compilation for performance-critical paths

### Step 11: Testing Considerations
- Create test cases for each validation rule
- Test edge cases and boundary conditions
- Validate that error messages are user-friendly
- Test with both valid and invalid data

### Step 12: Quality Assurance
- Verify the schema follows the established patterns
- Check that TypeScript types are properly inferred
- Ensure all validation rules are appropriate
- Confirm the schema has a clear, single responsibility
- Test that the schema handles edge cases appropriately

### Step 13: Integration
After creating the schema:
- Import it in forms using: `import { {entity}Schema } from '@/feature/{feature-name}/schema/{entity}Schema'`
- Use with react-hook-form and zodResolver
- Update documentation if necessary
- Consider adding JSDoc for better IDE support

## Common Mistakes to Avoid
- Creating schemas that are too permissive or restrictive
- Not providing clear error messages
- Creating schemas with multiple responsibilities
- Not handling optional fields properly
- Creating schemas that don't align with API requirements
- Not following consistent naming conventions
- Forgetting to export the inferred TypeScript type

## Reference Implementation
When implementing, always refer to existing schemas in `/src/feature/faq/schema` for pattern consistency, particularly the `addNewFaqCategorySchema.ts` and `createFaqItemSchema.ts` files which serve as reference implementations.