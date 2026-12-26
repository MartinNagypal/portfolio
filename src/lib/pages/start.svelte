<script>
    import { onMount } from "svelte";
    import { createRenderer, presets } from "https://esm.sh/hazeglow@0.6.1/core";

    const config = {
        "version": 1,
        "seed": 128224523,
        "shape": "mesh",
        "center": [
            0.47,
            0.51
        ],
        "size": [
            1.49,
            1.04
        ],
        "roundness": 0.87,
        "softness": 0.43,
        "rotation": 202,
        "rampDirection": 0.819,
        "angle": 302,
        "warp": 0.2,
        "warpScale": 1.7,
        "palette": [
            "#6fc8ff",
            "#c9a6ff",
            "#2861ff"
        ],
        "background": "#000000",
        "mesh": [
            [
                0.03,
                0.141,
                "#6fc8ff"
            ],
            [
                0.937,
                0.918,
                "#c9a6ff"
            ],
            [
                0.355,
                0.83,
                "#2861ff"
            ]
        ],
        "grain": 0.29,
        "motion": "none",
        "speed": 1.25,
        "loop": 14.5,
        "hover": 0.1,
        "hoverMode": "pull",
        "effect": "none",
        "effectSize": 32,
        "effectAmount": 0.5
    }
    const config_alt = {
        "version": 1,
        "seed": 128224523,
        "shape": "band",
        "center": [
            0.47,
            0.45
        ],
        "size": [
            1.49,
            0.95
        ],
        "roundness": 0.87,
        "softness": 0.07,
        "rotation": 202,
        "rampDirection": 0.49,
        "angle": 249,
        "warp": 0.08,
        "warpScale": 0.5,
        "palette": [
            "#6fc8ff",
            "#2861ff",
            "#c9a6ff"
        ],
        "background": "#0a0f1f",
        "mesh": [
            [
                0.03,
                0.141,
                "#6fc8ff"
            ],
            [
                0.923,
                0.536,
                "#c9a6ff"
            ],
            [
                0.479,
                0.722,
                "#2861ff"
            ],
            [
                0.113,
                0.964,
                "#0a0f1f"
            ],
            [
                0.99,
                0.964,
                "#0a0f1f"
            ],
            [
                0.275,
                1,
                "#0a0f1f"
            ],
            [
                0.482,
                0.988,
                "#0a0f1f"
            ],
            [
                0.819,
                0.99,
                "#0a0f1f"
            ]
        ],
        "grain": 0.35,
        "motion": "none",
        "speed": 1.25,
        "loop": 14.5,
        "hover": 0.1,
        "hoverMode": "pull",
        "effect": "none",
        "effectSize": 32,
        "effectAmount": 0.5
    }

    onMount(()=>{
        const canvas = document.getElementById("canvas");
        const renderer = createRenderer(canvas);

        if (renderer) {
            const dpr = Math.min(window.devicePixelRatio, 2);
            renderer.resize(window.innerWidth * dpr, window.innerHeight * dpr);
            renderer.render(config_alt, 0);
        }
    })

</script>

<section id="start">
    <canvas id="canvas"></canvas>
    <div class="content">
        <div id="nameContainer">
            <span id="name">Martin Nagypal</span>
            <span id="aka">aka. ChickenNuggget</span>
        </div>
        <div id="info">
                <span>Computer Science Student</span>
                <span>Homlabbing Enthusiast</span>
        </div>
    </div>
</section>


<style>
    #start {
        position: relative;
        height: 100dvh;
        color: var(--color-font-primary-light);
        font-weight: 500;
        font-size: 24px;
    }
    #canvas {
        height: 100dvh;
        width: 100dvw;
        display: block;
        position: absolute;
        padding: 0;
        margin: 0;
    }
    #start .content{
        display: flex;
        flex-direction: column;
        align-items: center;
        height: 100%;
        padding-top: 25dvh;
        gap: 0.75em;
    }
    #start #nameContainer{
        position: relative;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-direction: column;
        gap: 0.5em;
    }
    #start #name {
        font-size: clamp(2rem, 4vh, 4rem);
        @media (min-width: 1000px){
            font-size: clamp(1.5rem, 3vw, 4rem);
        }
        letter-spacing: 0.06em;
    }
    #start #aka {
        position: relative;
        font-size: clamp(1.25rem, 2vh, 2rem);
        @media (max-width: 1000px){
            font-size: clamp(1rem, 1.5vh, 1.75rem);
        }
        letter-spacing: 0.06em;
    }
    #start #info {
        color: #0A0F1F;
        font-size: clamp(1.25rem, 2vh, 2rem);
        @media (max-width: 1000px){
            font-size: clamp(1rem, 1.5vh, 1.75rem);
        }
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
    }
</style>