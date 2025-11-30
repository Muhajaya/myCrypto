<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>myCrypto</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">myCrypto</ion-title>
        </ion-toolbar>
      </ion-header>

      <div class="refresh-container">
        <ion-button expand="block" @click="refreshData" >
          Refresh Data
        </ion-button>
      </div>

      <div v-if="loading" class="ion-text-center ion-padding">
        <ion-spinner name="crescent">
          <p>Mengambil data...</p>
        </ion-spinner>
      </div>

      <ion-list v-else lines="full">
        <ion-item v-for="coin in coins" :key="coin.id" class="custom-item">
          <ion-grid>
            <ion-row class="ion-align-items-center">

              <ion-col size="3">
                <div class="label-small">Rank</div>
                <div class="value-big">{{coin.rank}}</div>
              </ion-col>

              <ion-col size="4">
                <div class="label-small">{{coin.name}}</div>
                <div class="value-big">{{coin.symbol}}</div>
              </ion-col>

              <ion-col size="5">
                <div class="label-small">USD</div>
                <div class="value-big">{{coin.price_usd}}</div>
              </ion-col>

            </ion-row>
          </ion-grid>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonList, IonItem, IonButton, IonGrid, IonRow, IonCol, IonSpinner } from '@ionic/vue';
import { ref, onMounted } from 'vue';

const coins = ref<any[]>([]);
const loading = ref(false);

const fetchCoins = async () => {
  loading.value = true;
  try {
    const response = await fetch ('https://api.coinlore.net/api/tickers/');
    const data = await response.json();
    coins.value = data.data;
  } catch (error) {
    console.error('Error:', error);
    alert('Gagal mengambil data');
  } finally {
    loading.value = false;
  }
};

const refreshData = () => {
  coins.value = [];
  fetchCoins();
};

onMounted(() => {
  fetchCoins();
});

</script>

<style scoped>
.refresh-containter {
  padding: 20px;
}

.custom-item {
  --padding-start: 0;
  --inner-padding-end: 0;
  margin-bottom: 2px;
}

.label-small {
  font-size: 12px;
  color: #ebebeb;
  margin-bottom: 4px;
}

.value-big {
  font-size: 18px;
  font-weight: bold;
  color: #fff;
}

ion-col {
  padding: 10px 5px;
}
</style>
