<script setup>
import { reactive } from 'vue';


const products = reactive([
{
    id: 1,
    name: 'Cappucino',
    rating: "4.0",
    description: 'Lorem ipsum dolor sit amet consectetur',
    price: 21000,
    recommended: true,
    favorite: false,    
},
{
    id: 2,
    name: 'Latte',
    rating: "4.0",
    description: 'Lorem ipsum dolor sit amet consectetur',
    price: 20000,
    recommended: true,
    favorite: false,
},
{
    id: 3,
    name: 'Aren Latte',
    rating: "4.0",
    description: 'Lorem ipsum dolor sit amet consectetur',
    price: 25000,
    recommended: false,
    favorite: false,
},
{
    id: 4,
    name: 'Matcha Latte',
    rating: "4.0",
    description: 'Lorem ipsum dolor sit amet consectetur',
    price: 22000,
    recommended: false,
    favorite: false,
}
]);

function toggleFavorite(product) {
    product.favorite = !product.favorite;
}

</script>
<template>
    <div class="product-container">
        <div>
            <h1 class="product-type">Recommended</h1>
            <div class="product-list">
                <template v-for="product in products" :key="product.id">
                    <div class="product-card" v-if="product.recommended">
                        <div class="product-image-container">
                            <div class="product-image"></div>
                            <div class="favorite-btn" :class="{ active: product.favorite }" @click="toggleFavorite(product)"></div>
                        </div>
                        <div class="product-info">
                            <div>
                                <div class="title">{{ product.name }}</div>
                                <div class="rating">
                                    <span class="rating-value">{{ product.rating }}</span>
                                    <span class="rating-icon" v-for="n in 4"></span>
                                </div>
                                <div class="description">{{ product.description }}</div>
                                <div class="price">Rp. {{ product.price.toLocaleString('id-ID') }}</div>
                            </div>
                        </div>
                        <div class="icon-product">
                            <div class="icon-sm"></div>
                        </div>
                    </div>
                </template>
            </div>
        </div>
        <div>
            <br>
            <h1 class="product-type">All Variants</h1>
            <div class="product-list">
                <template  v-for="product in products" :key="product.id">
                    <div class="product-card" v-if="!product.recommended">
                        <div class="product-image-container">
                            <div class="product-image"></div>
                            <div class="favorite-btn" :class="{ active: product.favorite }" @click="toggleFavorite(product)"></div>
                        </div>
                        <div class="product-info">
                            <div>
                                <div class="title">{{ product.name }}</div>
                                <div class="rating">
                                    <span class="rating-value">{{ product.rating }}</span>
                                    <span class="rating-icon" v-for="n in 4"></span>
                                </div>
                                <div class="description">{{ product.description }}</div>
                                <div class="price">Rp. {{ product.price.toLocaleString('id-ID') }}</div>
                            </div>
                        </div>
                        <div class="icon-product">
                            <div class="icon-sm"></div>
                        </div>
                    </div>
                </template>
            </div>
        </div>
    </div>
</template>
<style scoped>
.product-container{
    padding: 0 15px;
    padding-bottom: 90px;
}

.product-type{
    font-size: 18px;
    font-weight: 400;
}

.product-list{
    display: flex;
    flex-direction: column;
    gap: 15px;
    margin-top: 15px;
}

.product-card{
    display: flex;
    /* width: 100%; */
    height: 125px;
    background-color: rgb(238, 238, 238);
    align-items: center;
    border-radius: 25px;
    gap: 15px;
    padding: 7px;
}

.product-image-container{
    width: 50%;
    height: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
}

.product-image{
    width: 100%;
    height: 100%;
    background-color: rgb(160, 160, 160);
    border-radius: 25px;
    margin: 15px 0;
}

.product-info{
    width: 50%;
    display: flex;
    
}

.icon {
    width: 35px;
    height: 35px;
    border-radius: 50%;
    background-color: grey;
}

.icon-sm {
    width: 30px;
    height: 30px;
    border-radius: 50%;
    background-color: grey;
}

.icon-product{
    display: flex;
    flex-direction: column;
    height: 100%;
    justify-content: end;
}

.title{
    font-size: 16px;
    margin-bottom: 5px;
}

.description{
    font-size: 12px;
    margin: 5px 0;
    color: grey;
}

.rating{
    display: flex;
    align-items: center;
}

.rating-value{
    font-size: 14px;
    margin-right: 5px;
}

.rating-icon{
    width: 13px;
    height: 13px;
    border-radius: 50%;
    background-color: rgb(184, 184, 184);
    display: inline-block;
    margin-right: 5px;
}

.price{
    margin-top: 15px;
    font-size: 15px;
    font-weight: 600;
}

.favorite-btn{
    width: 30px;
    height: 30px;
    border-radius: 50%;
    background-color: rgb(190, 190, 190);
    position: absolute;
    flex-shrink: 0;
    top: 0;
    right: 0;
    transform: translate(-30%, 30%);
    transition: ease-in-out 0.2s;
}

.favorite-btn:hover{
    cursor: pointer;
    background-color: rgb(248, 130, 62);
}

.favorite-btn.active{
    background-color: rgb(248, 130, 62);
}
</style>