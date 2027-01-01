<script setup lang="ts">
import { onMounted } from 'vue';
import 'sarasa-mono-web/index.css';
import 'pretendard/dist/web/variable/pretendardvariable-dynamic-subset.css';

import HeaderComponent from '~/src/components/HeaderComponent.vue';
import FooterComponent from '~/src/components/FooterComponent.vue';

onMounted(() => {
    import('bootstrap/dist/js/bootstrap.bundle.min.js');
});
</script>

<template>
    <HeaderComponent />
    <div id="content-view">
        <NuxtPage />
    </div>
    <FooterComponent />
</template>

<style>
@font-face {
    font-family: 'KNPS Kkomi Pen Mono';
    font-style: normal;
    font-weight: 400;
    font-display: swap;
    src: url('https://cdn.jsdelivr.net/gh/dj-lumiere/kkomi-pen-mono@v1.2.1/fonts/woff2/KNPSKkomiPenMono-Regular.woff2') format('woff2');
}

:root {
    --background: light-dark(white, #333333);
    --background-dark: light-dark(#eee, #555);
    --text: light-dark(black, #e7e7e7);
    --base-color: #ffb6b6;
    --base-dark: #b45252;
    --base-color-sega: #0060a8;
    --base-color-konami: #e60012;
    --accent: light-dark(var(--base-color), var(--base-dark));
    --accent-reverse: light-dark(var(--base-dark), var(--base-color));
    --font-main: 'Pretendard Variable', sans-serif;
    --font-monospace: 'KNPS Kkomi Pen Mono', monospace;
    --header-height: 4em;
}

#app {
    width: 1120px;
    min-width: 640px;
    flex-direction: column;
    align-items: center;
}

#content-view {
    max-width: calc(100vw - 40px);
    flex-wrap: wrap;
    text-wrap: wrap !important;
    display: block;
    position: inherit;
    left: 0;
    right: 0;
    background: var(--background);
    color: var(--text);
    margin-left: 20px;
    margin-right: 20px;
    margin-top: calc(var(--header-height) + 10px);
    margin-bottom: 100px;
}

@media (max-width: 1100px) {
    #content-view {
        width: initial;
    }
}

nav {
    background-color: #ffd4d4;
}

h1,
h2,
h3 {
    font-family: var(--font-main);
    font-weight: 700;
}

h4,
h5,
h6 {
    font-family: var(--font-main);
    font-weight: 500;
}

h3,
h4 {
    margin-top: 12px;
}

h5,
h6 {
    margin-top: 8px;
}

body {
    font-family: var(--font-main);
    font-weight: 400;
}

blockquote {
    border-left: gray 0.4rem solid;
    padding-left: 0.6rem;
}

blockquote>cite {
    font-size: 0.9rem;
    color: grey;
}

pre,
code {
    font-family: var(--font-monospace);
    font-weight: 400;
}

pre {
    margin: 0 12px;
    border: grey 2px solid;
    border-radius: 12px;
    padding: 12px;
    background-color: var(--background-dark)
}

a {
    color: var(--base-dark);
}
</style>
