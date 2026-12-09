<template>
    <main>
        <Navigation />
        <div class="kw-layout-default">
            <slot/>
        </div>
        <Footer />
    </main>    
</template>

<script setup>
import Navigation from '@/components/navigation'
import Footer from '@/components/footer'
</script>