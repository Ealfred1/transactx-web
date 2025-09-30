<template>
  <section class="bg-white mt-20 relative isolate overflow-hidden px-6 py-20 sm:py-28 lg:px-8">
    <div class="mx-auto max-w-2xl lg:max-w-4xl" data-aos="fade-up" data-aos-duration="1000">
      <img class="mx-auto h-12 spinning-logo" src="/icon-black.svg" alt="Icon" />
      <figure class="mt-10">
        <blockquote class="text-center text-xl leading-8 text-gray-800 sm:text-2xl sm:leading-9">
          <p>“Working on this project is exciting and I can't wait to ship the goodness we are cooking and elevate our users”</p>
        </blockquote>
        <figcaption class="mt-10">
          <div class="mt-4 flex items-center justify-center space-x-3 text-base">
            <div class="font-semibold tx-text-primary">Akinlawon Dada</div>
            <svg viewBox="0 0 2 2" width="3" height="3" aria-hidden="true" class="fill-gray-900">
              <circle cx="1" cy="1" r="1" />
            </svg>
            <div class="text-gray-600">Co-founder of TransactX</div>
          </div>
        </figcaption>
      </figure>
    </div>
  </section>
</template>

<style scoped>
.spinning-logo {
  animation: logoSpinSequence 8s infinite;
}

@keyframes logoSpinSequence {
  0% {
    transform: rotate(0deg);
  }
  25% {
    transform: rotate(360deg);
  }
  30% {
    transform: rotate(360deg);
  }
  35% {
    transform: rotate(360deg);
  }
  40% {
    transform: rotate(720deg);
  }
  45% {
    transform: rotate(720deg);
  }
  50% {
    transform: rotate(720deg);
  }
  100% {
    transform: rotate(720deg);
  }
}
</style>
