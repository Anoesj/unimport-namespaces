# How to test
1. `pnpm i && pnpm dev`
2. See lots of errors in `app.vue`
3. Manually edit `.nuxt/types/imports.d.ts`:
  ```ts
  // Replace this line:
  const z: typeof import('../../app/utils/zod')['z']
  // With this line:
  export { z } from '../../app/utils/zod'
  ```
4. See errors go away (except the one at `typeof z.core.$ZodIssue` which is expected)