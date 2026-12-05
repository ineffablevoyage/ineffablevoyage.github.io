<!-- About -->

<script lang="ts">
    import { resolve } from '$app/paths';

    import background from "$lib/assets/images_vrac/ballon_goodomensfanzine_field.jpg";
</script>

<!-- <div
  class="flex-1 hero min-h-full"
//   style="background-image: url(https://img.daisyui.com/images/stock/photo-1507358522600-9f71e620c44e.webp);"
  style="background-image: url({background});"
> -->
<div
  class="flex-1 hero min-h-full"
>
    <!-- <div class="hero-overlay"></div> -->
    <div class="hero-content text-secondary-content text-center">
        <div class="card-xl card-side card-dash bg-base-200 w-3/4">
            <div class="card-body items-center text-center">
                <h2 class="card-title">About</h2>
                <!-- <p>The idea of the first fanzine was born from the collective mind of our French-speaking server, "De Bonnes Prédictions". The "what if" that started it all presented as so : "What if our dear ineffable husbands decided to visit France? And, since some of us are Belgians, they could probably make a little detour in the country of the best fries and pralines?"</p>
                <p>The project was on, and we enthusiastically got to work, and that how the first zine was created.</p>
                <p>The idea of a second zine came up sometimes later, and after some thoughts about what it could be about, a new project was on the work.</p> -->
                <br>
                <br>
                <!-- <p>These two projects came into fruitions as two zines, and you can learn more about them below.</p> -->
                <p>Learn more about the zines below !</p>
                <br>
                <div class="flex w-full flex-col card-actions items-center">
                    <div class="divider"></div>

                    <div class="flex-row">
                        <a class="btn btn-primary" href="{resolve("/ineffableVoyageZine")}">Ineffable Voyage</a>
                        <a class="btn btn-primary" href="{resolve("/ineffableCuisineZine")}">Ineffable Cuisine</a>
                    </div>

                    <div class="divider"></div>
                    <a class="btn btn-accent" href="https://www.instagram.com/ineffablevoyage_zine/">Instagram</a>
                </div>
            </div>
        </div>
    </div>
</div>



<!-- <div class="flex justify-center">
    <div class="card-xl card-dash bg-base-100 w-3/4">
        <div class="card-body items-center text-center">
            <h2 class="card-title">About</h2>
            <p>The idea of the first fanzine was born from the collective mind of our French-speaking server, "De Bonnes Prédictions". The "what if" that started it all presented as so : "What if our dear ineffable husbands decided to visit France? And, since some of us are Belgians, they could probably make a little detour in the country of the best fries and pralines?"</p>
            <p>The project was on, and we enthusiastically got to work.</p>
            <br>
            <br>
            <p>Learn more about our projects behiind !</p>
            <div class="card-actions justify-end">
                <a class="btn btn-primary" href="{resolve("/ineffableVoyageZine")}">Ineffable Voyage</a>
                <a class="btn btn-primary" href="{resolve("/ineffableCuisineZine")}">Ineffable Cusine</a>
            </div>
        </div>
    </div>
</div> -->