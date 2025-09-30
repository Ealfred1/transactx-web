<template>
  <div class="relative w-full overflow-clip">
    <Timeline 
      :data="timelineData" 
      title="Revolutionize Your Business"
      description="Discover how TransactX is transforming financial technology with innovative solutions and cutting-edge features that revolutionize the way you manage your finances."
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Timeline from '~/components/ui/Timeline.vue'

const timelineData = ref([
  {
    title: "Point on Sale (POS) Businesses",
    content: `
      <div>
        <p class="mb-8 text-xs font-normal text-neutral-800 md:text-sm dark:text-neutral-200">
          Do you run a POS business or tired of manually tracking your transactions across multiple platforms? With TransactX, you can sync all your accounts in real-time, giving you a comprehensive view of your financial health at your fingertips. - Our platform provides an up-to-the-minute snapshot of your financial activity.
        </p>
        <div class="grid grid-cols-2 gap-4">
          <img
            src="/transactx-app-dashboard.png"
            alt="TransactX Dashboard"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="POS Business"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Transaction Monitoring"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1559526324-4b87b5e36e44?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Financial Health"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
        </div>
      </div>
    `
  },
  {
    title: "Individuals",
    content: `
      <div>
        <p class="mb-8 text-xs font-normal text-neutral-800 md:text-sm dark:text-neutral-200">
          Tired of juggling various bills from different service providers? TransactX has got you covered with our comprehensive Bill Payment Service. We understand that life's expenses come in all shapes and sizes, from essential utilities like electricity and water to entertainment options like airtime top-ups and betting accounts.
        </p>
        <div class="grid grid-cols-2 gap-4">
          <img
            src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Bill Payment"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Utilities Payment"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1559526324-4b87b5e36e44?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Airtime Top-up"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Service Providers"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
        </div>
      </div>
    `
  },
  {
    title: "Banking the Unbanked",
    content: `
      <div>
        <p class="mb-8 text-xs font-normal text-neutral-800 md:text-sm dark:text-neutral-200">
          TransactX Personal Wallet with a dedicated NUBAN offers you security, speed, and flexibility. Your funds are protected, and transactions are encrypted for your peace of mind. Plus, with the ability to receive payments, it's not just a wallet; it's a everything. With your wallet, you can pay bills, do P2P transactions, receive payments for services or withdraw to your bank account.
        </p>
        <div class="grid grid-cols-2 gap-4">
          <img
            src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Personal Wallet"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="NUBAN Account"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1559526324-4b87b5e36e44?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="P2P Transactions"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Secure Banking"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
        </div>
      </div>
    `
  },
  {
    title: "+1 Side Hustle",
    content: `
      <div>
        <p class="mb-8 text-xs font-normal text-neutral-800 md:text-sm dark:text-neutral-200">
          TransactX Personal Wallet with a dedicated NUBAN offers you security, speed, and flexibility. Your funds are protected, and transactions are encrypted for your peace of mind. Plus, with the ability to receive payments, it's not just a wallet; it's a everything. With your wallet, you can pay bills, do P2P transactions, receive payments for services or withdraw to your bank account.
        </p>
        <div class="grid grid-cols-2 gap-4">
          <img
            src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Side Hustle"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Mini Agents"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1559526324-4b87b5e36e44?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Millennials"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
          <img
            src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=3000&auto=format&fit=crop&ixlib=rb-4.0.3"
            alt="Service Payments"
            width="500"
            height="500"
            class="h-20 w-full rounded-lg object-cover shadow-[0_0_24px_rgba(34,_42,_53,_0.06),_0_1px_1px_rgba(0,_0,_0,_0.05),_0_0_0_1px_rgba(34,_42,_53,_0.04),_0_0_4px_rgba(34,_42,_53,_0.08),_0_16px_68px_rgba(47,_48,_55,_0.05),_0_1px_0_rgba(255,_255,_255,_0.1)_inset] md:h-44 lg:h-60"
          />
        </div>
      </div>
    `
  }
])
</script>
