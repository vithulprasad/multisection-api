<script setup>
import { useRouter } from 'vue-router';

const router = useRouter();
   const handleSingleCatelog =(id)=>{
  
    router.push(`/components/cataloges/${id}`);
   }
</script>

     <template>
        ijdoigjodifgjiojgoi
            <ol class="breadcrumb">
              <li class="breadcrumb-item"><a href="#">Catalogues</a></li>  
            </ol>
            <div class="d-flex justify-content-end">
                <span class="badge bg-primary m-1">
                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 14 20">
                        <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 13A6 6 0 1 0 7 1a6 6 0 0 0 0 12Zm0 0v6M4.5 7A2.5 2.5 0 0 1 7 4.5"/>
                    </svg>
                </span>
                <span class="badge bg-success m-1">
                    <svg class="w-6 h-6 my-2 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 20">
                        <path d="M9.546.5a9.5 9.5 0 1 0 9.5 9.5 9.51 9.51 0 0 0-9.5-9.5ZM13.788 11h-3.242v3.242a1 1 0 1 1-2 0V11H5.304a1 1 0 0 1 0-2h3.242V5.758a1 1 0 0 1 2 0V9h3.242a1 1 0 1 1 0 2Z"/>
                    </svg>
                </span>
            </div>
    <div>
        <section class="section my-3" @click="handleSingleCatelog('jems')">
        <div class="card">
            <div class="card-body">
                <ul class="nav d-flex justify-content-between">
                    <li class="nav-item">
                        <h2 class="text-white w-100" href="#" tabindex="-1" aria-disabled="true">Jemes</h2>
                    </li>
                    <div>
                        <li class="nav-item">
                           <a class="nav-link  text-white" href="#" tabindex="-1" aria-disabled="true">4 itemes present</a>
                        </li>
                    </div>
                    <div class="d-flex">
                        <li class="nav-item">
                            <svg class="w-6 h-6 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 18">
                                <path d="M12.687 14.408a3.01 3.01 0 0 1-1.533.821l-3.566.713a3 3 0 0 1-3.53-3.53l.713-3.566a3.01 3.01 0 0 1 .821-1.533L10.905 2H2.167A2.169 2.169 0 0 0 0 4.167v11.666A2.169 2.169 0 0 0 2.167 18h11.666A2.169 2.169 0 0 0 16 15.833V11.1l-3.313 3.308Zm5.53-9.065.546-.546a2.518 2.518 0 0 0 0-3.56 2.576 2.576 0 0 0-3.559 0l-.547.547 3.56 3.56Z"/>
                                <path d="M13.243 3.2 7.359 9.081a.5.5 0 0 0-.136.256L6.51 12.9a.5.5 0 0 0 .59.59l3.566-.713a.5.5 0 0 0 .255-.136L16.8 6.757 13.243 3.2Z"/>
                            </svg>

                        </li>
                        <li class="nav-item w-25 h">
                            <svg class="w-4 h-4 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor">
                                <path d="M17 4h-4V2a2 2 0 0 0-2-2H7a2 2 0 0 0-2 2v2H1a1 1 0 0 0 0 2h1v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V6h1a1 1 0 1 0 0-2Z"/>
                            </svg>

                        </li>
                    </div>
                
                </ul>
            </div>
        </div>
    </section>
    <section class="section my-3" @click="handleSingleCatelog('gold23caret')">
        <div class="card">
            <div class="card-body">
                <ul class="nav d-flex justify-content-between">
                    <li class="nav-item">
                        <h2 class=" text-white w-100" href="#" tabindex="-1" aria-disabled="true">Gold 23caret</h2>
                    </li>
                    <div>
                        <li class="nav-item">
                           <a class="nav-link  text-white" href="#" tabindex="-1" aria-disabled="true">43 itemes present</a>
                        </li>
                    </div>
                    <div class="d-flex">
                        <li class="nav-item">
                            <svg class="w-6 h-6 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 18">
                                <path d="M12.687 14.408a3.01 3.01 0 0 1-1.533.821l-3.566.713a3 3 0 0 1-3.53-3.53l.713-3.566a3.01 3.01 0 0 1 .821-1.533L10.905 2H2.167A2.169 2.169 0 0 0 0 4.167v11.666A2.169 2.169 0 0 0 2.167 18h11.666A2.169 2.169 0 0 0 16 15.833V11.1l-3.313 3.308Zm5.53-9.065.546-.546a2.518 2.518 0 0 0 0-3.56 2.576 2.576 0 0 0-3.559 0l-.547.547 3.56 3.56Z"/>
                                <path d="M13.243 3.2 7.359 9.081a.5.5 0 0 0-.136.256L6.51 12.9a.5.5 0 0 0 .59.59l3.566-.713a.5.5 0 0 0 .255-.136L16.8 6.757 13.243 3.2Z"/>
                            </svg>

                        </li>
                        <li class="nav-item w-25 h">
                            <svg class="w-4 h-4 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor">
                                <path d="M17 4h-4V2a2 2 0 0 0-2-2H7a2 2 0 0 0-2 2v2H1a1 1 0 0 0 0 2h1v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V6h1a1 1 0 1 0 0-2Z"/>
                            </svg>

                        </li>
                    </div>
                </ul>
            </div>
        </div>
    </section>
    <section class="section my-3" @click="handleSingleCatelog('diomond')">
        <div class="card">
            <div class="card-body">
                <ul class="nav d-flex justify-content-between">
                    <li class="nav-item">
                        <h2 class=" w-100 text-white" href="#" tabindex="-1" aria-disabled="true">Diomonds</h2>
                    </li>
                    <div>
                        <li class="nav-item">
                           <a class="nav-link  text-white" href="#" tabindex="-1" aria-disabled="true">50 itemes present</a>
                        </li>
                    </div>
                    <div class="d-flex">
                        <li class="nav-item">
                            <svg class="w-6 h-6 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor" viewBox="0 0 20 18">
                                <path d="M12.687 14.408a3.01 3.01 0 0 1-1.533.821l-3.566.713a3 3 0 0 1-3.53-3.53l.713-3.566a3.01 3.01 0 0 1 .821-1.533L10.905 2H2.167A2.169 2.169 0 0 0 0 4.167v11.666A2.169 2.169 0 0 0 2.167 18h11.666A2.169 2.169 0 0 0 16 15.833V11.1l-3.313 3.308Zm5.53-9.065.546-.546a2.518 2.518 0 0 0 0-3.56 2.576 2.576 0 0 0-3.559 0l-.547.547 3.56 3.56Z"/>
                                <path d="M13.243 3.2 7.359 9.081a.5.5 0 0 0-.136.256L6.51 12.9a.5.5 0 0 0 .59.59l3.566-.713a.5.5 0 0 0 .255-.136L16.8 6.757 13.243 3.2Z"/>
                            </svg>

                        </li>
                        <li class="nav-item w-25 h">
                            <svg class="w-4 h-4 text-gray-800 dark:text-white" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="currentColor">
                                <path d="M17 4h-4V2a2 2 0 0 0-2-2H7a2 2 0 0 0-2 2v2H1a1 1 0 0 0 0 2h1v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V6h1a1 1 0 1 0 0-2Z"/>
                            </svg>

                        </li>
                    </div>
                </ul>
            </div>
        </div>
    </section>
    </div>
</template>

<style lang="scss" scoped>
   svg{
    height: 20px;
    width: 40px;
   }
</style>