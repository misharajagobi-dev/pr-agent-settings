# Organization Coding Standards

## Money handling
- Monetary amounts MUST use `decimal.Decimal` or integer minor units (cents).
  Binary floating point (`float`, `float32`, JS `Number` arithmetic on
  currency) is forbidden for money math.
- Displayed prices MUST be rounded half-up to 2 decimals at the boundary,
  never mid-calculation.

## Security
- Secrets, API keys, and tokens MUST never appear in source code. Load from
  environment variables or the secrets manager.
- All SQL MUST use parameterized queries. String concatenation or interpolation
  with user input in SQL is forbidden.
- All user input MUST be validated server-side; client-side validation is
  advisory only.
- User-provided strings rendered into HTML MUST be escaped.

## API stability
- Renaming or removing a public/exported field, function, or JSON key is a
  breaking change. Provide a deprecated alias for one release and notify
  consuming teams before removal.
- List endpoints MUST be paginated.

## Testing
- New behavior requires tests, including edge cases (zero, negative,
  boundary values) and error paths.
