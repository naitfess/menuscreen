<script setup>
import { ref } from 'vue';

const activeTab = ref(2);

const tabs = [{
    id: 1,
    name: 'All',
}, {
    id: 2,
    name: 'Coffee',
}, {
    id: 3,
    name: 'Non Coffee',
}, {
    id: 4,
    name: 'Snacks',
},{
    id: 5,
    name: 'Add-ons',
}
];

const setActiveTab = (tabId) => {
    activeTab.value = tabId;
};

</script>
<template>
    <div class="category-tab">
        <button class="tab" v-for="tab in tabs" :class="{ active: activeTab === tab.id }" :key="tab.id" @click="setActiveTab(tab.id)">
            <span>{{ tab.name }}</span>
        </button>
    </div>
</template>
<style scoped>
.category-tab {
    display: flex;
    gap: 10px;
    padding: 20px 15px;
    overflow-x: auto;
}

.tab {
    border: none;
    padding: 10px 20px;
    border-radius: 40px;
    background-color: lightgrey;
    color: grey;
    font-weight: 400;
    white-space: nowrap;
    font-size: 14px;
    transition: ease-out 0.3s;
}

.tab:hover{
    cursor: pointer;
    background-color: grey;
    color: white;
}

.tab.active{
    background-color: grey;
    color: white;
}
</style>