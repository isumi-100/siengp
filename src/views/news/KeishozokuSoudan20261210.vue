<script setup>
import ActivityPageLayout from '../../components/ActivityPageLayout.vue';

const pageData = {
  title: '「系所属相談」開催のお知らせ',
  description: '系所属についての迷いや不安、学生生活全般について、先輩学生に相談できます。',
};
</script>

<template>
  <ActivityPageLayout :title="pageData.title" :description="pageData.description">
    <template #details>
      <h3>対面相談会（事前申込不要）</h3>
      <p>開催日：12月9日（水）、1月8日（金）、15日（金）、20日（水）</p>
      <p>開催時間：各日12:45～15:00</p>
      <p>開催場所：大岡山キャンパス Taki Plaza 地下1階 相談ブース</p>
      <p>各日の担当ピアサポーターは<a href="https://www.titech.ac.jp/student-support/pdf/8ea3b80bbfacb472ad414eea7ad854d2.pdf">こちら</a></p>

      <h3>個別相談（事前申込制）</h3>
      <p>相談会以外の日程でも相談できます。</p>
      <p>相談対応期間：2027年3月3日（水）まで</p>
      <p>実施日時：個別に相談日時を設定します（土日祝日・火曜日を除く）。</p>
      <p>実施方法：対面またはZoom</p>
      <p>実施場所：対面の場合は、Taki Plaza 地下1階</p>
      <p>お申込み：下記の申込フォームよりお申込みください。</p>
      <p>お申込み内容を確認のうえ、担当者からご連絡いたします。</p>
      <p><a href="https://docs.google.com/forms/d/e/1FAIpQLSeduu8tofnTrfjj2XYPL9LfVXCk2w-vKNNfagnyUQKGvEVp0Q/viewform">個別相談申込フォーム</a></p>
    </template>
  </ActivityPageLayout>
</template>