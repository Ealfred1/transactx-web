<template>
  <div class="bg-white mx-auto max-w-7xl" id="NewsLetter">
    <div class="relative isolate overflow-hidden rounded-4 rounded-t-0 shadow-xl shadow-gray-100 border-t-1 tx-border-primary py-15 sm:py-20 lg:py-30">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="mx-auto grid max-w-2xl grid-cols-1 gap-x-8 gap-y-16 lg:max-w-none lg:grid-cols-2">
          <!-- Newsletter Form Section -->
          <div class="max-w-xl lg:max-w-lg" data-aos="fade-up" data-aos-duration="1000">
            <div class="flex items-center gap-3 mb-4">
              <h2 class="text-3xl font-semibold tracking-tight tx-text-primary sm:text-4xl">Subscribe to our newsletter</h2>
              <div class="newsletter-icon">
                <svg class="w-8 h-8 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                </svg>
              </div>
            </div>
            <p class="mt-4 text-base leading-8 text-gray-500">
              Don't miss out on the latest financial insights, tips, and exclusive offers. Join our squad by subscribing to our newsletter today 
              <span class="inline-block ml-1">🚀</span>
            </p>
            <div class="mt-8 flex max-w-md gap-x-3">
              <label for="email-address" class="sr-only">Email address</label>
              <input 
                id="email-address" 
                name="email" 
                type="email" 
                autocomplete="email" 
                required="true" 
                class="min-w-0 flex-auto rounded-lg border-2 border-gray-200 bg-white px-4 py-3 text-gray-800 focus:border-tx-primary focus:ring-2 focus:ring-tx-primary/20 outline-none transition-all duration-300 sm:text-sm sm:leading-6" 
                placeholder="Enter your email" 
              />
              <button 
                type="submit" 
                class="flex-none transition duration-300 ease-in-out rounded-lg transform hover:-translate-y-1 hover:scale-105 tx-bg-primary px-6 py-3 text-sm font-semibold text-white shadow-lg hover:shadow-xl focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-none"
              >
                Subscribe
              </button>
            </div>
          </div>

          <!-- Benefits Section -->
          <div class="grid grid-cols-1 gap-8 lg:pt-2">
            <!-- Periodic Insights -->
            <div class="flex flex-col items-start" data-aos="fade-up" data-aos-duration="1000" data-aos-delay="150">
              <div class="stacked-dots-icon mb-4">
                <div class="dot-container">
                  <div class="dot dot-1"></div>
                  <div class="dot dot-2"></div>
                  <div class="dot dot-3"></div>
                </div>
              </div>
              <dt class="text-lg font-semibold text-gray-800 mb-2">Periodic insights</dt>
              <dd class="text-base leading-7 text-gray-600">
                Join the TransactX community and gain access to our exclusive periodic financial insights.
              </dd>
            </div>

            <!-- No Spam -->
            <div class="flex flex-col items-start" data-aos="fade-up" data-aos-duration="1000" data-aos-delay="300">
              <div class="stacked-dots-icon mb-4">
                <div class="dot-container">
                  <div class="dot dot-1"></div>
                  <div class="dot dot-2"></div>
                  <div class="dot dot-3"></div>
                </div>
              </div>
              <dt class="text-lg font-semibold text-gray-800 mb-2">No spam</dt>
              <dd class="text-base leading-7 text-gray-600">
                We respect your inbox. Stay in the loop without the clutter and have a spam-free experience.
              </dd>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Newsletter Icon Animation */
.newsletter-icon {
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-5px);
  }
}

/* Stacked Dots Icon */
.stacked-dots-icon {
  position: relative;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.dot-container {
  position: relative;
  width: 24px;
  height: 24px;
}

.dot {
  position: absolute;
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

.dot-1 {
  width: 12px;
  height: 12px;
  background: linear-gradient(135deg, #AB0B4B, #457EAC);
  top: 0;
  left: 6px;
  animation-delay: 0s;
}

.dot-2 {
  width: 10px;
  height: 10px;
  background: linear-gradient(135deg, #457EAC, #AB0B4B);
  top: 8px;
  left: 2px;
  animation-delay: 0.3s;
}

.dot-3 {
  width: 8px;
  height: 8px;
  background: linear-gradient(135deg, #AB0B4B, #457EAC);
  top: 14px;
  left: 8px;
  animation-delay: 0.6s;
}

@keyframes pulse {
  0%, 100% {
    opacity: 0.7;
    transform: scale(1);
  }
  50% {
    opacity: 1;
    transform: scale(1.1);
  }
}

/* Enhanced Input Focus */
input:focus {
  box-shadow: 0 0 0 3px rgba(171, 11, 75, 0.1);
}

/* Button Hover Effects */
button:hover {
  box-shadow: 0 10px 25px rgba(171, 11, 75, 0.3);
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .stacked-dots-icon {
    width: 32px;
    height: 32px;
  }
  
  .dot-container {
    width: 20px;
    height: 20px;
  }
  
  .dot-1 {
    width: 10px;
    height: 10px;
    left: 5px;
  }
  
  .dot-2 {
    width: 8px;
    height: 8px;
    top: 6px;
    left: 1px;
  }
  
  .dot-3 {
    width: 6px;
    height: 6px;
    top: 12px;
    left: 7px;
  }
}
</style>

