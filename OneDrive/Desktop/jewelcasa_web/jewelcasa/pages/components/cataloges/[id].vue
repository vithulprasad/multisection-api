<script setup >
import { useRouter } from 'vue-router';

const router = useRouter();
   const handleSingleCataloguesList = (x)=>{

    router.push(`/components/cataloges/singlecateloglist/${x}`)
   }
</script>

<template>
        <ol class="breadcrumb">
                        <li class="breadcrumb-item">
                            <router-link to="/components/cataloges/">Catalogues</router-link>
                        </li>

                        <li class="breadcrumb-item ">Single Catalogue</li>
                    </ol>
    <div>
        <span>User ID: {{ $route.params.id }}</span>
    </div>

    <div class="row" >

            <div class="col-12 col-md-6 col-lg-6" @click="handleSingleCataloguesList('one')">
                <div class="card d-flex">
                    <div class="card-body d-flex">
                        <div class="buttons w-50 h-">
                            <div class="container">
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 1" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 2" class="img-fluid">
                                    </div>
                                </div>
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 3" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 4" class="img-fluid">
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="buttons w-50 ">
                           <h1>Golden Ring</h1>
                           <div class="d-flex justify-content-end">
                            <span class="badge bg-success m-1">
                                <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 20 14">
                                    <g stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2">
                                    <path d="M10 10a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z"/>
                                    <path d="M10 13c4.97 0 9-2.686 9-6s-4.03-6-9-6-9 2.686-9 6 4.03 6 9 6Z"/>
                                    </g>
                                </svg>
                                </span>
                                <span class="badge bg-primary m-1 d-flex justify-center items-center">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 18">
                                        <path d="M12.687 14.408a3.01 3.01 0 0 1-1.533.821l-3.566.713a3 3 0 0 1-3.53-3.53l.713-3.566a3.01 3.01 0 0 1 .821-1.533L10.905 2H2.167A2.169 2.169 0 0 0 0 4.167v11.666A2.169 2.169 0 0 0 2.167 18h11.666A2.169 2.169 0 0 0 16 15.833V11.1l-3.313 3.308Zm5.53-9.065.546-.546a2.518 2.518 0 0 0 0-3.56 2.576 2.576 0 0 0-3.559 0l-.547.547 3.56 3.56Z"/>
                                        <path d="M13.243 3.2 7.359 9.081a.5.5 0 0 0-.136.256L6.51 12.9a.5.5 0 0 0 .59.59l3.566-.713a.5.5 0 0 0 .255-.136L16.8 6.757 13.243 3.2Z"/>
                                    </svg>
                                </span>
                                <span class="badge bg-danger m-1">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 19">
                                        <path d="M10.013 4.175 5.006 7.369l5.007 3.194-5.007 3.193L0 10.545l5.006-3.193L0 4.175 5.006.981l5.007 3.194ZM4.981 15.806l5.006-3.193 5.006 3.193L9.987 19l-5.006-3.194Z"/>
                                        <path d="m10.013 10.545 5.006-3.194-5.006-3.176 4.98-3.194L20 4.175l-5.007 3.194L20 10.562l-5.007 3.194-4.98-3.211Z"/>
                                    </svg>
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-12 col-md-6 col-lg-6" @click="handleSingleCataloguesList('two')">
                <div class="card d-flex">
                    <div class="card-body d-flex">
                        <div class="buttons w-50 h-">
                            <div class="container">
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 1" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 2" class="img-fluid">
                                    </div>
                                </div>
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 3" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 4" class="img-fluid">
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="buttons w-50 ">
                           <h1>Golden Ring</h1>
                           <div class="d-flex justify-content-end">
                            <span class="badge bg-success m-1">
                                <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 20 14">
                                    <g stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2">
                                    <path d="M10 10a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z"/>
                                    <path d="M10 13c4.97 0 9-2.686 9-6s-4.03-6-9-6-9 2.686-9 6 4.03 6 9 6Z"/>
                                    </g>
                                </svg>
                                </span>
                                <span class="badge bg-primary m-1 d-flex justify-center items-center">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 18">
                                        <path d="M12.687 14.408a3.01 3.01 0 0 1-1.533.821l-3.566.713a3 3 0 0 1-3.53-3.53l.713-3.566a3.01 3.01 0 0 1 .821-1.533L10.905 2H2.167A2.169 2.169 0 0 0 0 4.167v11.666A2.169 2.169 0 0 0 2.167 18h11.666A2.169 2.169 0 0 0 16 15.833V11.1l-3.313 3.308Zm5.53-9.065.546-.546a2.518 2.518 0 0 0 0-3.56 2.576 2.576 0 0 0-3.559 0l-.547.547 3.56 3.56Z"/>
                                        <path d="M13.243 3.2 7.359 9.081a.5.5 0 0 0-.136.256L6.51 12.9a.5.5 0 0 0 .59.59l3.566-.713a.5.5 0 0 0 .255-.136L16.8 6.757 13.243 3.2Z"/>
                                    </svg>
                                </span>
                                <span class="badge bg-danger m-1">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 19">
                                        <path d="M10.013 4.175 5.006 7.369l5.007 3.194-5.007 3.193L0 10.545l5.006-3.193L0 4.175 5.006.981l5.007 3.194ZM4.981 15.806l5.006-3.193 5.006 3.193L9.987 19l-5.006-3.194Z"/>
                                        <path d="m10.013 10.545 5.006-3.194-5.006-3.176 4.98-3.194L20 4.175l-5.007 3.194L20 10.562l-5.007 3.194-4.98-3.211Z"/>
                                    </svg>
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="row">
            <div class="col-12 col-md-6 col-lg-6" @click="handleSingleCataloguesList('three')">
                <div class="card d-flex">
                    <div class="card-body d-flex">
                        <div class="buttons w-50 h-">
                            <div class="container">
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 1" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 2" class="img-fluid">
                                    </div>
                                </div>
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 3" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 4" class="img-fluid">
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="buttons w-50 ">
                           <h1>Golden Ring</h1>
                           <div class="d-flex justify-content-end">
                            <span class="badge bg-success m-1">
                                <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 20 14">
                                    <g stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2">
                                    <path d="M10 10a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z"/>
                                    <path d="M10 13c4.97 0 9-2.686 9-6s-4.03-6-9-6-9 2.686-9 6 4.03 6 9 6Z"/>
                                    </g>
                                </svg>
                                </span>
                                <span class="badge bg-primary m-1 d-flex justify-center items-center">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 18">
                                        <path d="M12.687 14.408a3.01 3.01 0 0 1-1.533.821l-3.566.713a3 3 0 0 1-3.53-3.53l.713-3.566a3.01 3.01 0 0 1 .821-1.533L10.905 2H2.167A2.169 2.169 0 0 0 0 4.167v11.666A2.169 2.169 0 0 0 2.167 18h11.666A2.169 2.169 0 0 0 16 15.833V11.1l-3.313 3.308Zm5.53-9.065.546-.546a2.518 2.518 0 0 0 0-3.56 2.576 2.576 0 0 0-3.559 0l-.547.547 3.56 3.56Z"/>
                                        <path d="M13.243 3.2 7.359 9.081a.5.5 0 0 0-.136.256L6.51 12.9a.5.5 0 0 0 .59.59l3.566-.713a.5.5 0 0 0 .255-.136L16.8 6.757 13.243 3.2Z"/>
                                    </svg>
                                </span>
                                <span class="badge bg-danger m-1">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 19">
                                        <path d="M10.013 4.175 5.006 7.369l5.007 3.194-5.007 3.193L0 10.545l5.006-3.193L0 4.175 5.006.981l5.007 3.194ZM4.981 15.806l5.006-3.193 5.006 3.193L9.987 19l-5.006-3.194Z"/>
                                        <path d="m10.013 10.545 5.006-3.194-5.006-3.176 4.98-3.194L20 4.175l-5.007 3.194L20 10.562l-5.007 3.194-4.98-3.211Z"/>
                                    </svg>
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            <div class="col-12 col-md-6 col-lg-6" @click="handleSingleCataloguesList('four')">
                <div class="card d-flex">
                    <div class="card-body d-flex">
                        <div class="buttons w-50 h-">
                            <div class="container">
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 1" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 2" class="img-fluid">
                                    </div>
                                </div>
                                <div class="row">
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 3" class="img-fluid">
                                    </div>
                                    <div class="col">
                                        <img src="https://i.pinimg.com/564x/42/4f/57/424f57bfd66036837a883cf8ac78a162.jpg" alt="Image 4" class="img-fluid">
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="buttons w-50 ">
                           <h1>Golden Ring</h1>
                           <div class="d-flex justify-content-end">
                            <span class="badge bg-success m-1">
                                <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 20 14">
                                    <g stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2">
                                    <path d="M10 10a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z"/>
                                    <path d="M10 13c4.97 0 9-2.686 9-6s-4.03-6-9-6-9 2.686-9 6 4.03 6 9 6Z"/>
                                    </g>
                                </svg>
                                </span>
                                <span class="badge bg-primary m-1 d-flex justify-center items-center">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 18">
                                        <path d="M12.687 14.408a3.01 3.01 0 0 1-1.533.821l-3.566.713a3 3 0 0 1-3.53-3.53l.713-3.566a3.01 3.01 0 0 1 .821-1.533L10.905 2H2.167A2.169 2.169 0 0 0 0 4.167v11.666A2.169 2.169 0 0 0 2.167 18h11.666A2.169 2.169 0 0 0 16 15.833V11.1l-3.313 3.308Zm5.53-9.065.546-.546a2.518 2.518 0 0 0 0-3.56 2.576 2.576 0 0 0-3.559 0l-.547.547 3.56 3.56Z"/>
                                        <path d="M13.243 3.2 7.359 9.081a.5.5 0 0 0-.136.256L6.51 12.9a.5.5 0 0 0 .59.59l3.566-.713a.5.5 0 0 0 .255-.136L16.8 6.757 13.243 3.2Z"/>
                                    </svg>
                                </span>
                                <span class="badge bg-danger m-1">
                                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 19">
                                        <path d="M10.013 4.175 5.006 7.369l5.007 3.194-5.007 3.193L0 10.545l5.006-3.193L0 4.175 5.006.981l5.007 3.194ZM4.981 15.806l5.006-3.193 5.006 3.193L9.987 19l-5.006-3.194Z"/>
                                        <path d="m10.013 10.545 5.006-3.194-5.006-3.176 4.98-3.194L20 4.175l-5.007 3.194L20 10.562l-5.007 3.194-4.98-3.211Z"/>
                                    </svg>
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        
</template>

<style lang="scss" scoped>

 .card {
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    transition: all 0.3s ease;
 }

 .card:hover {
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
    transform: translateY(-10px);
 }
 svg{
    height: 20px;
    width: 40px;
   }
</style>