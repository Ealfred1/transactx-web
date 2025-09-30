<template>
  <div class="relative w-96 h-96">
    <!-- Main globe sphere -->
    <div class="absolute inset-0 w-96 h-96 rounded-full bg-gradient-to-br from-blue-600 via-purple-600 to-pink-600 opacity-40 animate-pulse shadow-2xl"></div>
    
    <!-- Globe atmosphere -->
    <div class="absolute inset-2 w-92 h-92 rounded-full bg-gradient-to-br from-blue-400 via-purple-400 to-pink-400 opacity-20 animate-pulse" style="animation-delay: 0.5s;"></div>
    
    <!-- Rotating rings -->
    <div class="absolute inset-0 w-96 h-96 rounded-full border-2 border-blue-400 opacity-60 animate-spin" style="animation-duration: 20s;"></div>
    <div class="absolute inset-4 w-88 h-88 rounded-full border-2 border-purple-400 opacity-40 animate-spin" style="animation-duration: 15s; animation-direction: reverse;"></div>
    <div class="absolute inset-8 w-80 h-80 rounded-full border-2 border-pink-400 opacity-30 animate-spin" style="animation-duration: 25s;"></div>
    
    <!-- Network connection points -->
    <div class="absolute inset-0 w-96 h-96">
      <!-- Lagos, Nigeria -->
      <div class="absolute top-1/2 left-1/2 w-3 h-3 bg-green-400 rounded-full animate-ping transform -translate-x-1/2 -translate-y-1/2"></div>
      
      <!-- New York, USA -->
      <div class="absolute top-1/3 left-1/4 w-2 h-2 bg-blue-400 rounded-full animate-ping" style="animation-delay: 0.5s;"></div>
      
      <!-- London, UK -->
      <div class="absolute top-1/3 right-1/4 w-2 h-2 bg-purple-400 rounded-full animate-ping" style="animation-delay: 1s;"></div>
      
      <!-- Tokyo, Japan -->
      <div class="absolute bottom-1/3 right-1/3 w-2 h-2 bg-pink-400 rounded-full animate-ping" style="animation-delay: 1.5s;"></div>
      
      <!-- Sydney, Australia -->
      <div class="absolute bottom-1/4 left-1/3 w-2 h-2 bg-yellow-400 rounded-full animate-ping" style="animation-delay: 2s;"></div>
    </div>
    
    <!-- Connection arcs -->
    <svg class="absolute inset-0 w-96 h-96" viewBox="0 0 384 384">
      <!-- Lagos to New York -->
      <path d="M192,192 Q96,96 96,96" stroke="url(#gradient1)" stroke-width="2" fill="none" opacity="0.8" class="animate-pulse">
        <animate attributeName="opacity" values="0.3;1;0.3" dur="3s" repeatCount="indefinite"/>
      </path>
      
      <!-- Lagos to London -->
      <path d="M192,192 Q192,96 288,96" stroke="url(#gradient2)" stroke-width="2" fill="none" opacity="0.8" class="animate-pulse" style="animation-delay: 0.5s;">
        <animate attributeName="opacity" values="0.3;1;0.3" dur="3s" repeatCount="indefinite"/>
      </path>
      
      <!-- Lagos to Tokyo -->
      <path d="M192,192 Q288,192 288,288" stroke="url(#gradient3)" stroke-width="2" fill="none" opacity="0.8" class="animate-pulse" style="animation-delay: 1s;">
        <animate attributeName="opacity" values="0.3;1;0.3" dur="3s" repeatCount="indefinite"/>
      </path>
      
      <!-- Lagos to Sydney -->
      <path d="M192,192 Q96,288 96,288" stroke="url(#gradient4)" stroke-width="2" fill="none" opacity="0.8" class="animate-pulse" style="animation-delay: 1.5s;">
        <animate attributeName="opacity" values="0.3;1;0.3" dur="3s" repeatCount="indefinite"/>
      </path>
      
      <!-- Gradient definitions -->
      <defs>
        <linearGradient id="gradient1" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:#10b981;stop-opacity:1" />
          <stop offset="100%" style="stop-color:#3b82f6;stop-opacity:1" />
        </linearGradient>
        <linearGradient id="gradient2" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:#3b82f6;stop-opacity:1" />
          <stop offset="100%" style="stop-color:#8b5cf6;stop-opacity:1" />
        </linearGradient>
        <linearGradient id="gradient3" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:#8b5cf6;stop-opacity:1" />
          <stop offset="100%" style="stop-color:#ec4899;stop-opacity:1" />
        </linearGradient>
        <linearGradient id="gradient4" x1="0%" y1="0%" x2="100%" y2="100%">
          <stop offset="0%" style="stop-color:#ec4899;stop-opacity:1" />
          <stop offset="100%" style="stop-color:#f59e0b;stop-opacity:1" />
        </linearGradient>
      </defs>
    </svg>
    
    <!-- Floating data packets -->
    <div class="absolute inset-0 w-96 h-96">
      <div class="absolute top-1/4 left-1/4 w-1 h-1 bg-white rounded-full animate-ping opacity-60" style="animation-delay: 0s;"></div>
      <div class="absolute top-1/3 right-1/3 w-1 h-1 bg-white rounded-full animate-ping opacity-60" style="animation-delay: 0.8s;"></div>
      <div class="absolute bottom-1/3 left-1/3 w-1 h-1 bg-white rounded-full animate-ping opacity-60" style="animation-delay: 1.6s;"></div>
      <div class="absolute bottom-1/4 right-1/4 w-1 h-1 bg-white rounded-full animate-ping opacity-60" style="animation-delay: 2.4s;"></div>
    </div>
  </div>
</template>
