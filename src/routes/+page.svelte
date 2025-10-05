<script lang="ts">
    import logo from "$lib/assets/logo.png";
</script>

<div class="flex max-w-screen mt-6 mb-6 justify-center">
    <div
        class="bg-slate-500 rounded-xl border-2 p-2 max-w-3xl container text-center
        flex flex-col justify-center gap-4"
    >
        <div class="flex flex-col justify-center">
            <img src={logo} alt="RPG++ Logo" class="max-w-2xs m-auto" />

            <h1 class="text-3xl">RPG++ Game Engine</h1>
            <h2 class="text-2xl">..is coming soon!</h2>
        </div>
        <br />
        <div class="flex flex-col gap-2">
            <a
                href="https://github.com/CDevv/rpgpp"
                class="bg-[#2b3137] border-2 border-[#24292e] rounded-xl p-2
                hover:-translate-y-1 hover:bg-[#24292e] duration-200"
            >
                GitHub</a
            >
            <a
                href="https://discord.gg/Cmu8CByQ66"
                class="bg-[#7289da] border-2 border-[#424549] rounded-xl p-2
                hover:-translate-y-1 hover:bg-[#424549] duration-200"
                >Discord Server</a
            >
        </div>
    </div>
</div>

<style lang="postcss">
    @reference "tailwindcss";
    :global(html) {
        background-color: theme(--color-slate-400);
        color: theme(--color-slate-100);
    }

    @theme {
        --color-github-pr: #2b3137;
        --color-github-se: #24292e;
    }
</style>
