<template>
    <footer class="footer">
        본 사이트의 일부 항목에는 생성형 대형 언어 모델을 활용한 디자인이 적용되어 있습니다.
        ⓒ 2026 HotoRas, All rights reserved.
    </footer>
</template>
<style lang="css" scoped>
footer.footer {
    margin-top: 20px;
    padding: 10px;
    padding-left: 30px;
    font-size: 0.8em;
    min-width: 500px;
    overflow: scroll;

    z-index: 10;
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    background: #ffc6c6ee;
    color: black;

    & code {
        color: #333;
    }
}
</style>
