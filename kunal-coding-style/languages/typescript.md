# TypeScript / NestJS

## Tooling
- `strict: true`.
- typescript-eslint recommended plus eslint-config-prettier.
- Prettier with single quotes, trailing commas, 2-space indent and 100-character lines.

## Naming and files
- `camelCase` for values and functions, `PascalCase` for types and classes, `UPPER_SNAKE` for module constants.
- Kebab-case file names with a role suffix: `order.service.ts`, `order.repository.ts`, `order.types.ts`, `order.utils.ts`, `order.errors.ts`.

## Imports
- Group them: framework, then third-party, then shared libs, then relative.
- Use path aliases, never `../../../`.

## Utilities and services
- Utilities are exported `const` arrow functions in `*.utils.ts`.
- Services are `@Injectable()` classes with constructor injection, `private readonly` dependencies and `private readonly logger = new Logger(X.name)`.

## Types
- `interface` for contracts that get implemented or extended, `type` for unions and compositions.
- `enum` or `as const` for closed sets, `Record<K, V>` for lookups.
- `unknown` plus a guard (or zod or class-validator) for external data. Never `any`.

## NestJS
- DTOs use class-validator, with a global `ValidationPipe({ whitelist: true })`.
- One module per feature.
- IO goes behind interfaces or tokens.
- Config comes from `@nestjs/config` with a validated schema.
- Exception filters map domain errors to HTTP.
- `onModuleInit` and `onModuleDestroy` own resource lifecycle.

## Async
- Always await or return a promise.
- Use `Promise.all` in bounded chunks and `for await` for streams.
- Wrap each callback API once, in a helper that settles exactly once.

## Tests
- Jest with `Test.createTestingModule`.
- Mocks typed as `jest.Mocked<T>`.
- `*.spec.ts` next to the source.
