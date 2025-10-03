<script setup>
</script>
<template>
    <div class="summary-container">
        <div class="summary-button-container">
            <button class="summary-button">Total</button>
        </div>
    </div>
</template>
<style scoped>
.summary-container {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    margin-bottom: 15px;
}

.summary-button-container {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 0 25px;
}

.summary-button {
    border: none;
    border-radius: 40px;
    width: 100%;
    padding: 20px 0;
    background-color: rgb(248, 130, 62);
    font-size: 18px;
}
</style>