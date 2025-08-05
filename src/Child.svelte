<script>
    export let name;
    export let count = 0;
    export let onMessage = (data) => {};

    function sendData() {
        onMessage({ name, count })
    }
</script>

<p>Hello, {name}!</p>
<p>You have clicked the button {count} times.</p>
<button on:click={sendData}>Send Data to Parent</button>