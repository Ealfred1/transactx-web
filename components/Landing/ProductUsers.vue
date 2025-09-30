<template>
  <div class="mt-9xl py-10 sm:py-20" id="Stories">
    <!-- Full Width Timeline Section -->
    <div class="relative w-full overflow-clip">
      <TimelineDemo />
    </div>
  </div>
</template>

<script setup>
import { ArrowPathIcon, BanknotesIcon, BriefcaseIcon, CloudArrowUpIcon, FingerPrintIcon, LockClosedIcon, UserPlusIcon, WalletIcon } from '@heroicons/vue/24/outline'
import TimelineDemo from './TimelineDemo.vue'

const features = [
  {
    name: 'Point on Sale (POS) Businesses',
    domain: 'SME\'s, Micro-enterprises',
    description:
      'Running a POS business or tired of manually tracking your transactions across multiple platforms? With TransactX, you can sync all your accounts in real-time, giving you a comprehensive view of your financial health at your fingertips. Our platform provides an up-to-the-minute snapshot of your financial activity.',
    icon: BriefcaseIcon,
    url: 'pos-businesses.mp4'
  },
  {
    name: 'Individuals',
    domain: 'Service providers, Professionals',
    description:
      'Tired of managing various bills from different service providers? TransactX has you covered with our comprehensive Bill Payment Service. We understand that life\'s expenses come in all shapes and sizes, from essential utilities like electricity and water to entertainment options like airtime top-ups and digital services.',
    icon: BanknotesIcon,
  },
  {
    name: 'Banking the Unbanked',
    domain: 'Service providers, Professionals',
    description:
      'TransactX Personal Wallet with a dedicated NUBAN offers you security, speed, and flexibility. Your funds are protected, and transactions are encrypted for your peace of mind. Plus, with the ability to receive payments, it\'s not just a wallet; it\'s everything you need. With your wallet, you can pay bills, do P2P transactions, receive payments for services, or withdraw to your bank account.',
    icon: WalletIcon,
  },
  {
    name: 'Side Hustle Support',
    domain: 'Millennials, Mini agents',
    description:
      'TransactX Personal Wallet with a dedicated NUBAN offers you security, speed, and flexibility. Your funds are protected, and transactions are encrypted for your peace of mind. Plus, with the ability to receive payments, it\'s not just a wallet; it\'s everything you need. With your wallet, you can pay bills, do P2P transactions, receive payments for services, or withdraw to your bank account.',
    icon: UserPlusIcon,
  },
]
</script>


<style scoped>
#Stories{
background-color: rgb(248, 248, 248);
}
</style>


