---
theme: ./theme
title: "Reinventing JavaScript Tooling - Is this the End of Rollup and ESLint?"
website: lichter.io
handle: TheAlexLichter
favicon: https://lichter.io/img/me@2x.jpg
highlighter: shiki
lineNumbers: true
layout: intro
transition: none
---


---
layout: image
image: https://www.newegg.com/insider/wp-content/uploads/windows_xp_bliss-wide.jpg
---

---
layout: intro
---

# Which framework?

---

<div class="flex justify-center items-center h-full w-full">

<div class="grid grid-cols-4 gap-y-8 gap-x-32 items-center">
  <!-- Row 1 -->
  <logos-analog
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 100, duration: 400 } }"
  />
  <logos-angular-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 200, duration: 400 } }"
  />
  <logos-react
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 300, duration: 400 } }"
  />
  <logos-vue
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 400 } }"
  />

  <!-- Row 2 -->
  <logos-svelte-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 500, duration: 400 } }"
  />
  <logos-solidjs-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 600, duration: 400 } }"
  />
  <logos-ember
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 700, duration: 400 } }"
  />
  <logos-remix-icon
    class="filter filter-invert"
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 800, duration: 400 } }"
  />

  <!-- Row 3 -->
  <img
    src="https://raw.githubusercontent.com/TanStack/tanstack.com/refs/heads/main/public/images/logos/logo-color-600.png"
    class="w-20"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 900, duration: 400 } }"
  />
  <logos-laravel
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1000, duration: 400 } }"
  />
  <logos-ruby
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1100, duration: 400 } }"
  />
  <logos-marko
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1200, duration: 400 } }"
  />

  <!-- Row 4 -->
  <img
    src="https://vitepress.dev/vitepress-logo-large.svg"
    alt="VitePress"
    class="w-16 ml-2"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1300, duration: 400 } }"
  />
  <logos-qwik-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1400, duration: 400 } }"
  />
  <logos-redwoodjs
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1500, duration: 400 } }"
  />
  <logos-nuxt-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1600, duration: 400 } }"
  />
</div>

</div>

---
layout: intro
---

# Reinventing JavaScript Tooling

## Is This the End of Rollup and ESLint?

### c’t \<webdev> 2025

<style>

h2 {
  @apply !mt-16;
}

h3 {
  @apply !mt-32 !text-lg;
}
</style>

---
layout: two-cols
heading: About me
---

<template v-slot:default>
<div class="flex flex-col justify-center items-center h-full">
  <img class="w-75 rounded-full" src="https://lichter.io/img/me@2x.webp" />
  <h2 class="mt-4">Alexander Lichter</h2>
</div>
</template>

<template v-slot:right>
<VClicks class="space-y-2 mt-10 text-xl h-full">

* DevRel at <VoidzeroIconsVoidzeroLogo class="text-white" width="4rem" height="auto" />
* <mdi-account-check class="dark:text-green-100 text-green-700" /> **Web Engineering Consultant**
* <mdi-microphone /> Speaker & Instructor
* <logos-nuxt-icon /> Nuxt.js Team
* <mdi-github /><logos-bluesky class="text-sm mb-1 text-blue-400" /><mdi-youtube class="text-red-500" /><mdi-twitch class="text-purple-700" /> @TheAlexLichter
* <mdi-web /> [https://lichter.io](https://lichter.io)

</VClicks>
</template>

---
layout: intro
---

# What type of tools do you need <span v-click>in a high-quality web project?</span>

---

# What type of tools do you need...
...in a high-quality web project?

<VClicks>

* Package Manager
* Test Runner
* Linter
* Formatter
* Typechecker
* Bundler / Build Tool

</VClicks>

---
layout: intro
---

# *Traditional JavaScript tools <br>suck 🌶️

<div class="text-[5pt] absolute left-50 bottom-20">*some</div>

---

# Traditional JavaScript tools suck 🌶️
Some are...

<VClicks>

* Slow
* Unreliable
* Hard to configure
* Inconsistent
* Complex

</VClicks>

---
layout: intro
---

# Let's take a look at <br>popular tools


---

<div class="flex justify-center items-center h-full w-full">

<div class="grid grid-cols-4 gap-y-8 gap-x-32 items-center">
  <!-- Row 1 -->
  <logos-analog
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 100, duration: 400 } }"
  />
  <logos-angular-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 200, duration: 400 } }"
  />
  <logos-react
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 300, duration: 400 } }"
  />
  <logos-vue
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 400 } }"
  />

  <!-- Row 2 -->
  <logos-svelte-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 500, duration: 400 } }"
  />
  <logos-solidjs-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 600, duration: 400 } }"
  />
  <logos-ember
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 700, duration: 400 } }"
  />
  <logos-remix-icon
    class="filter filter-invert"
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 800, duration: 400 } }"
  />

  <!-- Row 3 -->
  <img
    src="https://raw.githubusercontent.com/TanStack/tanstack.com/refs/heads/main/public/images/logos/logo-color-600.png"
    class="w-20"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 900, duration: 400 } }"
  />
  <logos-laravel
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1000, duration: 400 } }"
  />
  <logos-ruby
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1100, duration: 400 } }"
  />
  <logos-marko
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1200, duration: 400 } }"
  />

  <!-- Row 4 -->
  <img
    src="https://vitepress.dev/vitepress-logo-large.svg"
    alt="VitePress"
    class="w-16 ml-2"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1300, duration: 400 } }"
  />
  <logos-qwik-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1400, duration: 400 } }"
  />
  <logos-redwoodjs
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1500, duration: 400 } }"
  />
  <logos-nuxt-icon
    size="4rem"
    v-motion
    :initial="{ y: -60, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { delay: 1600, duration: 400 } }"
  />
</div>

</div>

---
layout: intro
---

<h1 class="mt-12 flex justify-center items-center" v-motion :initial="{ scale: 0.1 }" :enter="{ scale: 3, transition: { duration: 500 } }">

<logos-gulp class="text-10xl"/>

</h1>

---
layout: intro
---

<h1 class="mt-12 flex justify-center items-center" v-motion :initial="{ scale: 3 }">

<logos-grunt class="text-10xl"/>

</h1>


---
layout: intro
---

<h1 class="mt-4 flex justify-center items-center" v-motion :initial="{ scale: 2.1 }">

<logos-vitejs class="text-10xl"/>

</h1>

---

# Vite gives you...

<VClicks depth="2">

* A development server with HMR
* Native ESM support
* Sensible defaults
* Rich plugin ecosystem
* Support for almost all major frameworks
* Optimized production builds
* And more...

</VClicks>

---
layout: intro
---

# The Shared Infrastructure <br> Of The Web

---

# Problems with Vite?

<VClicks>

* Slow dev server in **large projects**
* Production builds can be **inconsistent** with dev builds
* Multiple tools under the hood leading to **increased complexity**
* Builds are slow

</VClicks>

---

# Alternatives

<VClicks>

* **Not really!**
* Vite is "de-facto" standard
* <logos-webpack /> Older build tool, quite slow
* <logos-turbopack-icon /> Webpack-"successor", Next.js only (at the moment)
* Rspack/Rsbuild: Rustified Webpack-alternative but lacks ecosystem & others

</VClicks>


---
layout: intro
---

# Is this the end of Vite?

---
layout: intro
---

<img src="https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExZnMzOXZ2OWQwYmNvNnoyMnAzZHJhNTlsM3o1ZW96c2g0dmVwYmcyYSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/H5C8CevNMbpBqNqFjl/giphy.gif" class="h-80 mx-auto mb-6" />

<VClicks>

#### Said no one ever...

</VClicks>

---

# Current Vite "Stack"

<div class="flex flex-col items-center justify-center space-y-8">

  <!-- Vite Logo -->
  <logos-vitejs class="text-9xl mb-4" />

  <!-- Tool Logos and Responsibilities with swirl animation -->
  <div class="grid grid-cols-3 gap-12 mt-6">
    <div
      v-motion
      v-click
      :initial="{ x: -120, y: 0, scale: 0.7, opacity: 0.7 }"
      :enter="{ x: 0, y: 0, scale: 0.9, opacity: 1, transition: { delay: 100, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-esbuild size="2.5rem" />
      <span class="font-semibold mt-2">esbuild</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Pre-bundling, Transforms,<br>
        and Minification
      </span>
    </div>
    <div
      v-motion
      v-click
      :initial="{ y: 80, scale: 0.7, opacity: 0.7 }"
      :enter="{ y: 0, scale: 0.9, opacity: 1, transition: { delay: 200, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-rollup size="2.5rem" />
      <span class="font-semibold mt-2">Rollup</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Bundling, Plugins,<br>
        and (limited) Chunk Control
      </span>
    </div>
    <div
      v-motion v-click
      :initial="{ x: 120, y: 0, scale: 0.7, opacity: 0.7 }"
      :enter="{ x: 0, y: 0, scale: 0.9, opacity: 1, transition: { delay: 300, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-swc size="2.5rem" />
      <span class="font-semibold mt-2">SWC</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Alternative for Transforms<br>
        React Fast Refresh
      </span>
    </div>
  </div>

</div>

---
layout: intro
---

# Why not <span class="underline">unifying</span> <br>the underlying bundler?

---


# Current Vite "Stack"

<div class="flex flex-col items-center justify-center space-y-8">

  <!-- Vite Logo -->
  <logos-vitejs class="text-9xl mb-4" />

  <!-- Tool Logos and Responsibilities with swirl animation -->
  <div class="grid grid-cols-3 gap-12 mt-6">
    <div class="flex flex-col items-center">
      <logos-esbuild size="2.5rem" />
      <span class="font-semibold mt-2">esbuild</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Pre-bundling, Transforms,<br>
        and Minification
      </span>
    </div>
    <div class="flex flex-col items-center">
      <logos-rollup size="2.5rem" />
      <span class="font-semibold mt-2">Rollup</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Bundling, Plugins,<br>
        and (limited) Chunk Control
      </span>
    </div>
    <div class="flex flex-col items-center">
      <logos-swc size="2.5rem" />
      <span class="font-semibold mt-2">SWC</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Alternative for Transforms<br>
        React Fast Refresh
      </span>
    </div>
  </div>

</div>

---

# Rolldown-Vite

<div class="flex flex-col items-center justify-center space-y-8">

  <!-- Vite Logo -->
  <logos-vitejs class="text-9xl mb-4 -mt-10"
    v-motion
    :initial="{ scale: 1 }"
    :enter="{ scale: 1.5, y: 40, transition: { delay: 1000, duration: 600 } }" />

  <!-- Tool Logos and Responsibilities with swirl animation -->
  <div class="grid grid-cols-3 gap-12 mt-6">
    <div
      v-motion
      :initial="{ x: 0, y: 0, scale: 0.9, opacity: 1 }"
      :enter="{ x: -120, y: 0, scale: 0.9, opacity: 0, transition: { delay: 100, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-esbuild size="2.5rem" />
      <span class="font-semibold mt-2">esbuild</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Pre-bundling, Transforms,<br>
        and Minification
      </span>
    </div>
    <div
      v-motion
      :initial="{ y: 0, scale: 0.9, opacity: 1 }"
      :enter="{ y: 80, scale: 0.7, opacity: 0, transition: { delay: 200, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-rollup size="2.5rem" />
      <span class="font-semibold mt-2">Rollup</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Bundling, Plugins,<br>
        and (limited) Chunk Control
      </span>
    </div>
    <div
      v-motion
      :initial="{ x: 0, y: 0, scale: 0.9, opacity: 0.9 }"
      :enter="{ x: 120, y: 0, scale: 0.7, opacity: 0, transition: { delay: 300, duration: 500 } }"
      class="flex flex-col items-center"
    >
      <logos-swc size="2.5rem" />
      <span class="font-semibold mt-2">SWC</span>
      <span class="text-center text-xs text-gray-400 mt-1">
        Alternative for Transforms<br>
        React Fast Refresh
      </span>
    </div>
  </div>
</div>

---

# Rolldown-Vite

<div class="flex flex-col items-center justify-center space-y-8">
  <div class="relative">
    <div class="relative inline-block">
      <logos-vitejs size="14.45rem" class="mb-4 -mt-10" />
      <span class="absolute bottom-0 right-2">
        <VoidzeroIconsRolldown size="7rem" class="rounded-full shadow-2xl border-2 border-black/50" />
      </span>
    </div>
  </div>
</div>

---
layout: intro
---

# Why another bundler?!

---
layout: intro
---

# What is a bundler?!

<VClicks>

And why do I need one?

</VClicks>

---

<img src="https://user-images.githubusercontent.com/1402241/126045972-c0a1e9db-d3fc-46a4-b836-1567043a65ce.png" class="h-90 mx-auto">
<span class="text-xs">

[Source](https://github.com/pahen/madge/issues/289)

</span>

---

<img src="/treemap-chart.png" class="h-100 mx-auto">

---
layout: intro
---

# Why?

---

<img src="https://pbs.twimg.com/media/F8K5cyBawAAtbDh?format=jpg&name=large" alt="No build!?" class="h-100 mx-auto"> 

<noto-cross-mark v-click class="text-6xl text-red-500 transition-all duration-200" v-drag="[414,119,167,147]" />

---

````md magic-move
```jsx
function HelloWorld() {
  return (
    <div>
      <h1>Hello c't webdev!</h1>
    </div>
  );
}
```
```vue
<script setup>
import { ref } from 'vue';
const message = ref("Hello c't webdev!");
</script>

<template>
  <div>
    <h1>{{ message }}</h1>
    <p>This is a simple SFC component.</p>
    <input v-model="message" />
  </div>
</template>
```
```ts
const a: number = '1'
```
```ts
const a: number = '1'
```
```js
import { format } from 'date-fns'
console.log(format(new Date(), 'yyyy-MM-dd'))
```
```js
const e=6048e5,t=3600*24;t*7,t*365.2425;const n=Symbol.for(`constructDateFrom`);
function r(e,t){return typeof e==`function`?e(t):e&&typeof e==`object`&&
n in e?e[n](t):e instanceof Date?new e.constructor(t):new Date(t)}
function i(e,t){return r(t||e,e)}let a={};function o(){return a}
function s(e,t){let n=o(),r=t?.weekStartsOn??t?.locale?.options?.weekStartsOn??
n.weekStartsOn??n.locale?.options?.weekStartsOn??0,a=i(e,t?.in),s=a.getDay(),
c=(s<r?7:0)+s-r;
return a.setDate(a.getDate()-c),a.setHours(0,0,0,0),a}function c(e,t){
return s(e,{...t,weekStartsOn:1})}function l(e,t){let n=i(e,t?.in),
a=n.getFullYear(),o=r(n,0);o.setFullYear(a+1,0,4),o.setHours(0,0,0,0);
let s=c(o),l=r(n,0);l.setFullYear(a,0,4),l.setHours(0,0,0,0);let u=c(l);
return n.getTime()>=s.getTime()?a+1:n.getTime()>=u.getTime()?a:a-1}
function u(e){let t=i(e),n=new Date(Date.UTC(t.getFullYear(),
t.getMonth(),t.getDate(),t.getHours(),t.getMinutes(),t.getSeconds(),t.getMilliseconds()));
return n.setUTCFullYear(t.getFullYear()),e-+n}function d(e,...t)
{let n=r.bind(null,e||t.find(e=>typeof e==`object`));return t.map(n)}
function f(e,t){let n=i(e,t?.in);return n.setHours(0,0,0,0),n}
function p(e,t,n){let[r,i]=d(n?.in,e,t),a=f(r),o=f(i),s=+a-u(a),c=+o-u(o);
return Math.round((s-c)/864e5)}function m(e,t){let n=l(e,t),i=r(t?.in||e,0);
return i.setFullYear(n,0,4),i.setHours(0,0,0,0),c(i)} /*...*/ 
```
````

<svg v-click="[3,4]" v-drag="[127,49,12,40]" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 6 3" enable-background="new 0 0 6 3" height="6" width="12"><g fill="#f14c4c"><polygon points="5.5,0 2.5,3 1.1,3 4.1,0"/><polygon points="4,0 6,2 6,0.6 5.4,0"/><polygon points="0,2 1,3 2.4,3 0,0.6"/></g></svg>

---

# What is a bundler?!
And why do I need one?


<VClicks depth="2"> 

* Transforms your non-JS code into JavaScript
* Removes unused code from dependencies
* Combines/spreads your code and dependencies into files (chunks)
  * Allows to load unneeded JS on demand and not initially
  * Reduce network requests and waterfalls
* Smaller bundles due to minification

</VClicks>

---
layout: intro
---

# <logos-rollup />

---

# Rollup

<VClicks>

* Bundler
* Created by Rich Harris
* Has one of the best plugin APIs out there
* Excellent dead code elimination and optimizations
* Unopinionated

</VClicks>

---

# Problems?

<VClicks>

* The "reason" for slow builds
* Not good at fine-grained chunking
* No built-in JSX support
* Can't do syntax-lowering without plugins
* No Node-style module resolution

</VClicks>

---

## Alternatives

<VClicks>

* <logos-esbuild />
* <logos-webpack /> 😉
* <logos-turbopack-icon />
* Rspack
* Something else?!

</VClicks>

---

<img src="https://external-preview.redd.it/IAMB6TV2YcGBo67tBJGJLpE9T2HnPTR_acYEe4uJrG8.png?auto=webp&s=d8f1ca2c748425d0c6a81f5de20c9297739e56a1" class="h-100 mx-auto">

---

<h1 class="text-center">Time to meet Rolldown</h1>
<div class="grid grid-cols-5">
  <div class="col-span-4">
  <VClicks depth="2">

  * <span class="underline font-bold">More</span> **than a "rustified" Rollup!**
  * Combines the best parts of prior art:
    * Rollup's API and compat to the plugin ecosystem
    * Speed and behavior from esbuild (such as `inject`)
    * Inspiration for optimization features from webpack (advanced chunking)
  * Experimental features:
    * Built-in HMR
    * Import map generation
    * CSS Bundling (WIP)
    * First class Module Federation (WIP)
  * Built-in Minifier and Transformer via [Oxc](https://oxc.rs/)

  </VClicks>

</div>

  <div class="col-span-1">
    <div class="h-full flex justify-end items-center">      
      <VoidzeroIconsRolldown
        size="10rem"
        v-motion
        :initial="{ y: -400, rotate: 0, opacity: 0 }"
        :enter="{ y: 0, rotate: 360, opacity: 1, transition: { duration: 800 } }"
      />
    </div>
  </div>
</div>

---

# Real World Impact


<VClicks depth="2">

* Up to 22.3x build time reduction for production builds with `rolldown-vite`
* Reduced memory requirements when building
* Can lead to smaller bundles

</VClicks>

---

# Real World Impact

<div class="flex flex-col items-center space-y-8 mt-8">
  <img
    v-motion
    :initial="{ y: 300, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { duration: 600 } }"
    src="/nuxt-ci-fails.jpg"
    class="h-70 mx-auto"
  >
</div>

---

# Real World Impact

<div class="flex flex-col items-center space-y-8 mt-8">
  <img
    v-motion
    :initial="{ y: 300, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { duration: 600 } }"
    src="/nuxt-minimal-app-size.png"
    class="mx-auto"
  >
</div>

---

# Real World Impact
  
<div class="flex flex-col items-center space-y-8 mt-8">
  <img
    src="/rolldown-vite-perf-wins.png"
    class="mx-auto"
    :initial="{ y: 300, opacity: 0 }"
    :enter="{ y: 0, opacity: 1, transition: { duration: 600 } }"
  >
</div>

---

# Real World Impact

<LineChart />

---
layout: intro
---

# Is this the end of Rollup?

---

# Is this the end of Rollup?

<VClicks>

* For new projects? **Possibly**
* For existing projects? **Partially** (e.g. Vite 8 upgrade)
* Rollup will stay around for a long time
* **And the API will live on!**

</VClicks>

---

# Transformer

<VClicks>

* "Non-JS" to JS
* Syntax Lowering
* Type stripping
* Creating `.d.ts`
* Custom transforms

</VClicks>

---
layout: intro
---

<logos-babel class="scale-300" />

---

# Babel

<VClicks>

* The most popular JavaScript transformer
* Plugin-based architecture
* Supports almost all JavaScript syntax features via plugins
* Huge ecosystem
* Widely used in the industry
* Used for e.g. the React Compiler
* Stable

</VClicks>

---

# Problems

<VClicks>

* *Very* slow
* Only slowly adapting new features
* Complex configuration via `.babelrc`
* Multiple (unnecessary) transforms

</VClicks>

---

# Alternatives

<VClicks>

* <logos-esbuild class="text-[30pt] mt-4" />
* <logos-swc class="text-[30pt] mt-4" />
* <VoidzeroIconsOxc class="text-[30pt] mt-4" />

</VClicks>


---
layout: intro
---

<VoidzeroIconsOxc class="text-9xl mb-4" />

# Oxc

## The JavaScript Oxidation Compiler

---

# `oxc-transform`

<VClicks depth="2">

* Built-in React Refresh
* Built-in support for `styled-components`
* [Fastest](https://github.com/oxc-project/bench-transformer) transformer

</VClicks>

---

# Oxc Transformer: Transforming and lowering

<BarChart
  :tools="[{name: 'oxc', value: 0.1952 }, { name: 'swc', value: 0.7636 }, { name: 'babel', value: 11.6479 }]"
  title="Speed comparison for transforming & lowering to ES2015 (lower is better)"
  unitLegend="Time to transform (in ms)"
   />

---
layout: intro
---

# Is this the end of Babel?

---

# Is this the end of Babel?

<VClicks depth="2">

* **Well...**
* **Not yet!** It is still used by "modern" projects (e.g. TanStack Start or the React Compiler)
* Babel does much more than transforming too
* One day, we will have a Babel-like API but with the speed of Rust
* Using Babel for transforms only is **obsolete**
  * Unless you have to support SystemsJS or whatnot

</VClicks>

---
layout: intro
--- 

# Linter

---

# Linter

<VClicks>

* Statically analyzes code for potential errors and enforces coding standards
* Helps maintain code quality and consistency across a codebase
* Allows customization with own rules and plugins

</VClicks>

---
layout: intro
---

# <logos-eslint />

---

# ESLint

<VClicks>

* Go-to for Linting in the front-end world
* Supports not only JS and TS but also HTML
* Rich ecosystem and tons of plugins and rules
* Type-aware linting via `@typescript-eslint`
* Highly configurable
* Stable and widely adopted

</VClicks>

---

# Problems?

<VClicks>

* Weird & buggy caching
* Multi-threading is experimental and barely brings performance gains
* Slow for larger codebases

</VClicks>

---

# Alternatives

<VClicks depth="2">

* Difficult!
* Needs to be faster *and* support the ecosystem
* Often, type-aware linting is the perf killer
* Two interesting options
  * <logos-biomejs-icon />
  * <VoidzeroIconsOxc /> 

</VClicks>

---

<img src="https://external-preview.redd.it/IAMB6TV2YcGBo67tBJGJLpE9T2HnPTR_acYEe4uJrG8.png?auto=webp&s=d8f1ca2c748425d0c6a81f5de20c9297739e56a1" class="h-100 mx-auto">

---

# Oxlint

<VClicks depth="2">

* Linter for JavaScript and TypeScript (including JSX/TSX)
* Partial custom component support for now (`<script>` part of Vue/Svelte/... components)
* 50~100x faster than ESLint
* 600+ rules ported from popular ESLint plugins
* Used in [Preact](https://github.com/preactjs/preact/blob/main/oxlint.json), [Bun](https://github.com/oven-sh/bun/blob/main/oxlint.json), [Vue](https://github.com/vuejs/core/pull/13326) (PR open), Shopify, Airbnb, Mercedes-Benz, and many other projects
</VClicks>

---

# Is Oxlint stable?

<VClicks depth="2">

* Yes, but a lot of features are being worked on!
* Type-Aware linting (in preview)
* JS Plugin support (in preview)
  * Goal: Performant while being as ESLint-compatible as possible
* Fine-grained (per-glob) configuration

</VClicks>

---

# Oxlint: Real-World Impact


```
Finished in 22.5s on 264925 files with 101 rules using 10 threads.
```

---

# Oxlint: Custom JS Plugins

<Code>

````md magic-move
```jsonc
// .oxlintrc.json
{ 
}
```
```jsonc
// .oxlintrc.json
{ 
  "jsPlugins": [
    "eslint-plugin-solid"
  ]
}
```
```jsonc
// .oxlintrc.json
{ 
  "jsPlugins": [
    "eslint-plugin-solid"
  ],
  "rules": {
    "solid/imports": "error"
  }
}
```
```jsonc
// .oxlintrc.json
{ 
  "jsPlugins": [
    "./my-awesome-plugin.ts"
  ],
  "rules": {
    "some-custom-name/naming-is-hard": "error"
  }
}
```
```jsonc
// .oxlintrc.json
{ 
  "jsPlugins": [
    "eslint-plugin-solid",
    "./my-awesome-plugin.ts"
  ],
  "rules": {
    "solid/imports": "error",
    "some-custom-name/naming-is-hard": "error"
  }
}
```
````

</Code>


---

# Is this the end of ESLint?

<VClicks>

* Oxlint is stable, but JS Plugins are still not stable
* So is type-aware linting
* No custom component support (yet)
* For small to medium projects: **Absolutely**
* For larger projects: **It depends**

</VClicks>

---
layout: intro
---

# Formatter

---

# Formatter

<VClicks>

* Automatically formats code to follow a consistent style
* Improves code readability and maintainability
* Reduces debates over code style in code reviews (I wish)

</VClicks>

---
layout: intro
---

# <logos-prettier />

---

# Prettier

<VClicks>

* Versatile formatter
* Supports multiple languages
* Per-file and also "embedded" (CSS in JS etc.)

</VClicks>

---

# Problems

<VClicks>

* Slow (again...)
* [Polarizing](https://antfu.me/posts/why-not-prettier) opinionated behavior
* Barely configurable

</VClicks>

---

# Alternatives

<VClicks depth="2">

* <logos-eslint />?!
  * [Stylistic](https://eslint.style/) Rules
  * [Not a formatter](https://www.joshuakgoldberg.com/blog/configuring-eslint-prettier-and-typescript-together/)!
* <logos-prettier /> ?!?!
  * With `Oxc` as a parser
  * Faster 
* <logos-biomejs-icon />
  * 90%-ish prettier-compatible
  * Way faster
  * Recently brittle behavior and memory-leaks
* <VoidzeroIconsOxc />

</VClicks>

---

<img src="https://external-preview.redd.it/IAMB6TV2YcGBo67tBJGJLpE9T2HnPTR_acYEe4uJrG8.png?auto=webp&s=d8f1ca2c748425d0c6a81f5de20c9297739e56a1" class="h-100 mx-auto">

---

# Oxfmt


<VClicks depth="2">

* Pre-alpha
* Performant formatter with prettier-compatible defaults
  * Goal: >99% Prettier compatibility
* Addressing issues such as line wrapping, print width
* Built-in sorting
* First class Tailwind Support planned
* [RFC open](https://github.com/oxc-project/oxc/discussions/13608) - please share your thoughts!

</VClicks>

---

# Impact & Speed

<VClicks depth="2">

* First preliminary benchmarks
* 2-3x faster than Biome
* **45x faster** than Prettier
  * More than **30x faster** than Prettier with Oxc as parser
* Better prettier conformance than Biome
  * Switching should not cause huge diffs -> Easy adoption

</VClicks>

---

# Is This the End of Prettier?

---

# Is This the End of Prettier?

<VClicks>

* **So far no!** 
* But let's talk again in a bit
* Biome has good compat but is rather unstable (according to users)
* Oxfmt isn't production-ready yet

</VClicks>

---
clicks: 4
---

<div
  class="flex flex-col items-center justify-center"
  v-motion
  :initial="{ y: 0 }"
  :enter="{y: 150 }"
  :click-1="{ y: 0, transition: { duration: 600 } }"
  :click-2="{ y: -150, transition: { duration: 600 } }"
  :click-3="{ y: -300, scale: 1, transition: { duration: 600 } }"
  :click-4="{ y: 150, scale: 2.5, transition: { duration: 600 } }"
>
  <!-- Framework Level -->
  <div class="flex flex-col items-center">
    <span class="text-3xl font-bold mb-2">Your Framework</span>
    <span class="text-gray-400 text-sm mt-1">Application code, UI, logic</span>
  </div>

  <!-- Down Arrow -->
  <span :class="$clicks < 1 && 'invisible'" class="text-4xl">↓</span>

  <!-- Vite Level -->
  <div :class="$clicks < 1 && 'invisible'" class="flex flex-col items-center">
    <logos-vitejs size="4rem" class="mb-2" />
    <span class="text-2xl font-semibold">Vite</span>
    <span class="text-gray-400 text-sm mt-1">Build tool, dev server, plugin system (and more?!?)</span>
  </div>

  <!-- Down Arrow -->
  <span :class="($clicks < 2 || $clicks > 3) && 'invisible'" class="text-4xl">↓</span>

  <!-- Rolldown Level -->
  <div :class="$clicks < 2 && 'invisible'" class="flex flex-col items-center">
    <VoidzeroIconsRolldown size="4rem" class="mb-2 rounded-full shadow-2xl border-2 border-black/50" />
    <span class="text-xl font-semibold">Rolldown</span>
    <span class="text-gray-400 text-sm mt-1">Bundler, HMR, DCE & Treeshaking, Chunking</span>
  </div>

  <!-- Down Arrow -->
  <span :class="$clicks < 3 && 'invisible'" class="text-4xl my-2">↓</span>

  <!-- Oxc Level -->
  <div :class="$clicks < 3 && 'invisible'" class="flex flex-col items-center">
    <VoidzeroIconsOxc size="4rem" class="mb-2" />
    <span class="text-lg font-semibold">Oxc</span>
    <span class="text-gray-400 text-sm mt-1">Parser, Resolver, Transformer,  Minifier, Linter, Formatter</span>
  </div>
</div>

---
layout: two-cols
heading: Future plans of Rolldown-Vite
---

<VClicks depth="2">

* Phase 1 (current)
  * Separate package to stabilize and test `rolldown-vite`
* Phase 2 (soon)
  * Vite 8 beta
  * No separate package anymore
* Phase 2.5
  * Optional Full Bundle Mode
* Phase 3
  * Merge changes into `vite` when stable
  * Rolldown is now the default Bundler for `vite`
 
</VClicks>

<template #right>

<div class="flex flex-col items-center justify-center space-y-8 mt-16">
  <div class="relative">
    <div class="relative inline-block">
      <logos-vitejs size="15rem" class="mb-4" />
      <span class="absolute bottom-0 right-2">
        <VoidzeroIconsRolldown size="7rem" class="rounded-full shadow-2xl border-2 border-black/50" />
      </span>
    </div>
  </div>
</div>

</template>

---

# Full Bundle Mode?!

<VClicks depth="2">

* Vite's Dev Server is *unbundled* and fast
* Slow **Dev** Server with large (enterprise-level) projects
  * Tens of thousands of requests as no bundling exist
  * Would perform better with bundling
* Goals
  * Same or better dev server perf for small to medium projects
  * Better dev server startup / hard reload performance for large projects

</VClicks>

---

<img src="https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExbDJia3hsODBibno1eDVyeXY3dnA4MXI3Z2FkZWI2eHdmeWtjbmpwMiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/5bivKwxhVzshNk2Rjw/giphy.gif" class="h-80 mx-auto mb-6" />

---
layout: intro
---

# Is this the end of traditional JS-based tooling?

---
layout: intro
---

# No<span v-click>t yet!</span>
## <span v-click>But it is the start of a new era</span>

---
layout: intro
---

# What you can do now...

<img src="https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExZ2Zrc3lqM3czOWgxZjZ2a3kwNjBvcTl3bGEyZTJpZnIyYmd3MDJtbSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/KEzKof5eQcgXgTP94Y/giphy.gif" class="h-60 mx-auto mb-6" v-click />

<div v-click>

## Switching is easy!

</div>

---

# Rolldown-Vite

````md magic-move
```json
{
  "dependencies": {
    "vite": "^7.0.0"
  }
}
```
```json
{
  "dependencies": {
    "vite": "npm:rolldown-vite@latest"
  }
}
```
````

<VClicks>

* No application code change required!
* Might need to tweak Vite config if you use advanced features

</VClicks>

---

# Oxlint

<VClicks depth="2">

* `npx oxlint .` for a quick check!
* With type-aware linting: `pnpm add -D oxlint oxlint-tsgolint@latest`
* `pnpm oxlint --type-aware`
* Have an ESLint Config? Use [the migration script](https://github.com/oxc-project/oxlint-migrate)
  * And `eslint-plugin-oxlint` if you still need ESLint for some rules

</VClicks>

---

# Oxfmt

* Wait for the alpha

---

# Oxfmt

* ~~Wait for the alpha~~ Or don't and be adventurous
<VClicks>

* But make sure you commit everything before
* `npx oxfmt .`

</VClicks>

---
layout: intro
---

# That's not the end yet!

<VClicks> 

## We want to unify the whole toolchain

# **VITE+**

<div class="!text-white">

[https://viteplus.dev/](https://viteplus.dev/)

</div>


</VClicks>


<style>
h2 {
  @apply !mb-16;
}

</style>


---


# Thanks a lot to my sponsors!
<img src="https://raw.githubusercontent.com/manniL/static/main/sponsors.svg" class="h-80 mx-auto" alt="My GitHub sponsors">

---
layout: two-cols
heading: Thank you for your attention!
---

<template v-slot:default>

<div class="flex flex-col justify-center items-center h-full">
<img
  class="w-75 rounded-full"
  src="https://lichter.io/img/me@2x.webp"
  />
  <h2 class="mt-4">Alexander Lichter</h2>
</div>

</template>

<template v-slot:right>

<div class="space-y-2 mt-10 text-xl h-full">

* DevRel at <VoidzeroIconsVoidzeroLogo class="text-white" width="4rem" height="auto" />
* <mdi-account-check class="dark:text-green-100 text-green-700" /> Web Engineering Consultant
* <mdi-microphone /> Speaker & Instructor
* <logos-nuxt-icon /> Nuxt.js Team
* <mdi-github /><logos-bluesky class="text-sm mb-1 text-blue-400" /><mdi-youtube class="text-red-500" /><mdi-twitch class="text-purple-700" /> @TheAlexLichter
* <mdi-web /> [https://lichter.io](https://lichter.io)

</div>

</template>
