<template>
  <footer class="mt-auto bg-slate-950 px-6 py-8 text-white sm:px-10">
    <div class="mx-auto flex max-w-7xl flex-col gap-6 sm:flex-row sm:items-center sm:justify-between">
      <RouterLink to="/" class="flex w-fit items-center gap-3" aria-label="Sync home">
        <span class="grid size-9 place-items-center rounded-lg bg-blue-500 font-bold">S</span>
        <span class="text-lg font-semibold">Sync</span>
      </RouterLink>
      <p class="max-w-md text-sm text-slate-300">A clearer way to keep projects and people moving together.</p>
      <nav aria-label="Footer navigation" class="flex flex-wrap gap-x-5 gap-y-2 text-sm text-slate-300">
        <RouterLink to="/projects" class="hover:text-white">Projects</RouterLink>
        <RouterLink to="/developers" class="hover:text-white">Developers</RouterLink>
        <RouterLink to="/about" class="hover:text-white">About</RouterLink>
      </nav>
      <p class="text-xs text-slate-400">© {{ new Date().getFullYear() }} Sync</p>
    </div>
  </footer>
</template>
