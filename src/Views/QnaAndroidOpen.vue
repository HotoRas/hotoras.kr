<script setup lang="ts">
import QnaComponent from '../components/QnaComponent.vue';
</script>
<template>
    <h2>Google의 Android 보안 정책 변경에 대한 Q&amp;A</h2>
    <span class="information-qna">
        Google의 Android 보안 정책 변경에 대하여 Q&amp;A를 작성하고자 합니다.<br>
        본 사태에 대해서는 <a href="https://keepandroidopen.org">Keep Android Open</a>에서 확인하실 수 있습니다.
    </span>
    <div class="content qna-android-open">
        <QnaComponent title="대상이 되는 Android 버전은 어떻게 되나요?" tag="android">
            일반적으로 Google Play 보안 정책 업데이트를 수신할 수 있는 모든 장치가 해당됩니다.<br>
            Android 8.0 Oreo 이상이 해당된다고 생각하시면 됩니다.
        </QnaComponent>
        <QnaComponent title="무엇이 문제가 되나요?" tag="android">
            일반 사용자의 경우 "대부분은" 영향이 없을 전망입니다. 그러나 아래 조건의 경우 문제가 됩니다.
            <ul>
                <li>기업 내에서 사용하는 어플리케이션, 업무용 기기 어플리케이션의 경우에도 개발자 등록을 해야 설치가 가능합니다.</li>
                <li>앱 개발을 배우는 학생이 테스트 서명으로 패킹한 APK는 일반적인 사용자가 설치할 수 없습니다.</li>
                <li>인증이 갱신되지 않은 일부 Google Play상 어플리케이션은 시행일부로 일반적인 사용자의 설치가 불가하게 됩니다.</li>
            </ul>
        </QnaComponent>
        <QnaComponent title="무엇을 요구하고 있는 건가요?" tag="android">
            Google은 등록에 다음을 요구합니다.
            <ul>
                <li>USD 25.00/yr의 등록 수수료</li>
                <li>Google 서비스 약관에 대한 소급 동의</li>
                <li>정부 발행 신분증 사본</li>
                <li>개인 서명 키의 소유 증명</li>
                <li>해당 키로 서명하고 있는 및 향후 서명할 모든 어플리케이션 식별자</li>
            </ul>
            단, 등록 수수료 및 신분증 사본과 같은 사항은 기존 Google Play 어플리케이션 등록 정책 (2025년판)과 동일합니다.
        </QnaComponent>
        <QnaComponent title="저는 원스토어 쓰는데, 영향이 있나요?" tag="android-kr">
            개발자 인증에 참여하는 스토어는 아래와 같습니다.
            <ul>
                <li>Google Play</li>
                <li>Samsung Galaxy Store</li>
                <li>HONOR App Market</li>
                <li>OPlus OPPO App Market</li>
                <li>Transsion Palm Store</li>
                <li>vivo V-Appstore</li>
                <li>Xiaomi GetApps</li>
            </ul>
            원스토어는 이에 등록되어 있지 않습니다. 즉, <b class="accent">서비스 이용에 영향이 있습니다</b>.
        </QnaComponent>
        <QnaComponent title="피할 방법이 있나요?" tag="android">
            해당 이용 계약 변경에 대해 피할 방법은 없는 것으로 알려져 있습니다.
        </QnaComponent>
        <QnaComponent title="미인증 어플리케이션 설치는 여전히 가능한가요?" tag="android">
            Google은 다음 경로로 사이드로드가 가능함을 안내합니다.
            <ul>
                <li>APK, XAPK, AAB를 직접 설치하거나 별도의 스토어에서 설치할 때:
                    <ol>
                        <li>시스템 설정 내 기기 정보로 들어갑니다.</li>
                        <li>소프트웨어 정보 내 빌드 번호를 7번 탭해 개발자 모드를 켭니다.</li>
                        <li>개발자 모드 내 앱 > "인증되지 않은 개발자의 앱"을 탭해 들어갑니다.</li>
                        <li>설정 변경에 대한 <b class="accent">경고문에 동의</b>하고 재부팅합니다.</li>
                        <li>24시간 경과 후 같은 메뉴에서 허용 기간을 선택합니다. 7일과 무기한 중 선택할 수 있습니다.</li>
                        <li>"이 작업이 유발하는 위험을 이해했습니다"와 같은 <b class="accent">경고 문구에 동의</b>합니다.</li>
                    </ol>
                </li>
                <li>ADB, Android SDK를 통해 설치할 때: 별도의 절차 없이 여전히 사이드로드할 수 있습니다.</li>
            </ul>
        </QnaComponent>
    </div>
</template>
<style scoped>
.content {
    padding-top: 35px;
    display: flex;
    flex-wrap: wrap;
    gap: 16px;

    & code {
        border-radius: 4px;
        padding: 0.05rem 0.2rem;
        background-color: #88888833;
    }

    & pre {
        border-radius: 6px;
        padding: 0.1rem 0.3rem;
        background-color: #88888844;
    }

    & del {
        color: gray;
    }

    & .accent {
        color: var(--base-dark);
    }
}
</style>
