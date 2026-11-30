# Vercel build fixes

This package includes fixes for the TypeScript errors shown in the supplied Vercel build log:

- Removed `erasableSyntaxOnly` from `tsconfig.app.json` because the project pins TypeScript 5.7.2, which does not support that compiler option.
- Corrected month-length calculations to use `new Date(year, monthIndex, 0)`.
- Corrected invalid two-argument calls to `Number(...)` in roster date calculations.
- Corrected the AuthScreen call to match its zero-prop component signature.
- Narrowed the optional `employeeId` search result to a string before passing it to React state.

## Important verification note

The build could not be executed in this environment because npm dependencies could not be downloaded (the package registry connection timed out, and the local npm cache does not contain all locked packages). The fixes above address the specific compiler errors visible in the supplied Vercel log, but a successful clean build/deployment is not claimed until Vercel runs the build successfully.

Do not include a local `.env` file in GitHub. Keep `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` configured in Vercel Project Settings.
