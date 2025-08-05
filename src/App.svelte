<script>
  import Child from './Child.svelte'
  let name = 'Svelte'
  let count = 0;
  let username = ''
  let receivedData = null;

  function handleMessage(data) {
    receivedData = data;
    console.log('Received from child:', data);
  }
</script>

<main>

  <h1>Welcome to the {name} App!</h1>
  <p>This is the main application component.</p>
  <button on:click={() => count += 1}>Count: {count}</button><br><br>

  <input type="text" bind:value={username} placeholder="Enter your name" />
  <p>Hello, {username ? username : 'Guest'}!</p>
  <p>Type your name in the input box above.</p>

  <ul>
    {#each ['Vue', 'React', 'Angular', 'Svelte'] as framework}
      <li>{framework}</li>
    {/each}
  </ul>

  {#if count > 0 }
    <p>You have clicked the button {count} times.</p>
  {:else}
    <p>Click the button to start counting!</p>
  {/if}

  <Child name={username} count={count} onMessage={handleMessage} />

  {#if receivedData}
    <div style="margin-top: 20px; padding: 10px; background: #e0e0e0; border-radius: 5px;">
      <h3>Data received from child:</h3>
      <p>Name: {receivedData.name}</p>
      <p>Count: {receivedData.count}</p>
    </div>
  {/if}

</main>

<style>
  main {
    text-align: center;
    padding: 1em;
    background-color: #f0f0f0;
  }
  
  h1 {
    color: #333;
  }
  
  p {
    font-size: 1.2em;
  }
</style>
