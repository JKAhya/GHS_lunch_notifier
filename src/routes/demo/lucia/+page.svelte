<script>
    import {enhance} from '$app/forms';

    let {data} = $props();
</script>

<h1>Hi, {data.user.username}!</h1>
<p>Your user ID is {data.user.id}.</p>
<form action="?/logout" method="post" use:enhance>
    <button>Sign out</button>
</form>
