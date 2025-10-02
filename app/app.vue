<template>
  <div>Hi</div>
</template>

<script setup lang="ts">
type ZodIssue = z.core.$ZodIssue;
//              ^ Cannot find namespace 'z'.

type ZodIssuePlease = typeof z.core.$ZodIssue;
//                                  ^ Property '$ZodIssue' does not exist on type 'typeof import(...)'.

/*
  NOTE: The only workaround that works for the issue above is to add
  `export type $ZodIssue = z.core.$ZodIssue;`  in `utils/zod.ts`.
  That's bad DX though, especially if `z.core.$ZodIssue` would have had generics
  that you'd need to redefine!
*/

// PoC of workaround mentioned above:
type ZodIssueWorkaround = $ZodIssueWorkaround;

type ZodArray = z.core.$ZodArray;
//              ^ Cannot find namespace 'z'.

// This does not have the generics 'z.core.$ZodArray' has, so it's not very usable without copying the generics over...
type ZodArrayWorkaroundButNoGenerics = $ZodArrayWorkaroundButNoGenerics;

const aString: z.ZodType = z.string();
//             ^ Cannot find namespace 'z'.

// Works as a workaround, but this sucks...
const aStringWorkaround: InstanceType<typeof z.ZodType> = z.string();
</script>
