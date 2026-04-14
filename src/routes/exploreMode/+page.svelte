<script>
    import { Card } from 'flowbite-svelte';
    const white_openings = [
        "King's Pawn Game",
        "Roy Lopez",
        "Italian Game",
        "Queen's Gambit", 
        "London System",
        "English Opening",
        "Scotch Game",
        "Vienna Game",
        "King's Gambit",
        "Catalan Opening"
    ];
    const black_openings = [
        "Sicilian Defense",
        "French Defense",
        "Caro-Kann Defense", 
        "King's Indian Defense", 
        "Queen's Gambit Declined",
        "Slav Defense",
        "Nimzo-Indian Defense", 
        "Pirc Defense", 
        "Scandinavian Defense", 
        "Alekhine Defense"
    ]
</script>

<main>
    <h1 class="text-bold text-center uppercase text-xl m-5">Explore Mode</h1>
    <div class="border border-black w-5/6 mx-auto">
        <div class="border border-black m-5 p-5">
            <h3 class="m-3">White's Opening</h3>
            <div class="grid grid-cols-3 gap-5 text-center">
                {#each white_openings as whiteOpenings}
                    <Card class="p-3">{whiteOpenings}</Card>
                {/each}
            </div>
        </div>

        <hr/>

        <div class="border border-black m-5 p-5">
            <h3 class="m-3">Black's Opening</h3>
            <div class="grid grid-cols-3 gap-3 text-center">
                {#each black_openings as blackOpenings}
                    <Card class="p-3">{blackOpenings}</Card>
                {/each}
            </div>
        </div>
    </div>
</main>