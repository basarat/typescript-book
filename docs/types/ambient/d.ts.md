### Declaration file

Use `declare` to describe a value that already exists at runtime. For example, suppose a script loaded before your application defines a global variable named `foo`. Describe it in a declaration file.

```ts
// global.d.ts
declare var foo: number;
```

Put the assignment in a TypeScript source file included in the same project.

```ts
// main.ts
foo = 123;
```

The declaration lets TypeScript check the assignment. It emits no JavaScript and does not create `foo`. An assignment in a `.d.ts` file is a compiler error.

You have the option of putting these declarations in a `.ts` file or in a `.d.ts` file. We highly recommend that in your real world projects you use a separate `.d.ts` (start with one called something like `global.d.ts` or `vendor.d.ts`).

If a file has the extension `.d.ts` then each root level definition must have the `declare` keyword prefixed to it. This helps make it clear to the author that there will be *no code emitted by TypeScript*. The author needs to ensure that the declared item will exist at runtime.

> * Ambient declarations is a promise that you are making with the compiler. If these do not exist at runtime and you try to use them, things will break without warning.
* Ambient declarations are like docs. If the source changes the docs need to be kept updated. So you might have new behaviours that work at runtime but no one's updated the ambient declaration and hence you get compiler errors.
