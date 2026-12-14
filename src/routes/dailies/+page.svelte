<script lang='ts'>

    let count = $state(0)

    const onChange = (e: any) => {
        count += e.target!.checked ? 1 : -1
    }

    const reset = () => {
        document.querySelectorAll('input[type="checkbox"]:checked').forEach((e: any) => e.click())
    }

    const dailies = [
        ["Wordle", "https://www.nytimes.com/games/wordle/index.html"],
        ["Quordle", "https://www.merriam-webster.com/games/quordle/#/classic"],
        ["Krillion", "https://krillion.io/"],
        ["Duotrigordle", "https://duotrigordle.com/game/daily/normal"],
        ["Globle", "https://globle-game.com/"],
        ["Flagle", "https://www.flagle.io/"],
        ["Tradle", "https://tradle.net/"],
        ["Connections", "https://www.nytimes.com/games/connections"],
        ["The Mini", "https://www.playminicrossword.com/"],
        ["The Midi", "https://midicrossword.com/"],
        ["Spelling Bee", "https://www.nytimes.com/puzzles/spelling-bee"],
        ["Poople", "https://poople.io/"],
        ["Isaaconnect", "https://isaaconnect.com/"],
        ["Pokedoku", "https://pokedoku.com/"],
        ["Power Scadle", "https://powerscadle.com/"],
        ["Aniguessr", "https://aniguessr.com/"],
        ["Galaxies", "https://www.puzzle-galaxies.com/"],
    ]

</script>

{#snippet dailylink(name: string, url: string)}
    <li><input type="checkbox" onchange={onChange} name={name} id={name}><a href={url} target="_blank">{name}</a></li>
{/snippet}


<h3>Just a dailies checklist</h3>
Done : { count }

<button onclick={reset}>Reset</button>

<ul>
    {#each dailies as daily (daily[0])}
        {@render dailylink(daily[0], daily[1])}
    {/each}
</ul>

<style>
    button {
        all: unset;
    }
    ul {
        list-style-type: square;
    }
</style>