<template>
  <div class="relative flex py-8 px-2 gap-10 h-full">
    <div class="w-full p-5 mx-auto bg-white dark:bg-neutral-900 group h-full">
      <div class="flex flex-1 w-full h-full flex-col space-y-2">
        <img
          src="/transactx-app-dashboard.png"
          alt="TransactX Dashboard"
          width="800"
          height="800"
          class="h-full w-full aspect-square object-cover object-left-top rounded-sm"
        />
      </div>
    </div>
    <div class="absolute bottom-0 z-40 inset-x-0 h-60 bg-gradient-to-t from-white dark:from-black via-white dark:via-black to-transparent w-full pointer-events-none" />
    <div class="absolute top-0 z-40 inset-x-0 h-60 bg-gradient-to-b from-white dark:from-black via-transparent to-transparent w-full pointer-events-none" />
  </div>
</template>
