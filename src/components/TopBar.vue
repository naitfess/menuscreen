<script setup>
</script>
<template>
    <div class="top-bar-container">
        <div class="top-bar">
            <div>
                <div class="icon"></div>
            </div>
            <div class="search">
                <div class="icon"></div>
                <input type="text" placeholder="Search coffee" class="search-bar" />
            </div>
            <div>
                <div class="icon"></div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.top-bar-container {
    width: 100%;
}

.top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 50px 15px;
    background-color: lightgrey;
    gap: 15px;
}

.icon {
    width: 35px;
    height: 35px;
    border-radius: 50%;
    background-color: rgb(164, 164, 164);
    flex-shrink: 0;
}

.search{
    display: flex;
    align-items: center;
    background-color: white;
    padding: 10px 20px;
    border-radius: 40px;
    gap: 7px;
    width: 100%;
}

.search-bar{
    border: none;
    padding: 10px 0;
    font-size: 16px;
    width: 100%;
}

.search-bar:focus{
    outline: none;
}
</style>