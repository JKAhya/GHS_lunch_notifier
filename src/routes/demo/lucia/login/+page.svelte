<script>
    import {enhance} from '$app/forms';

    let {form} = $props();
</script>

<h1>Login/Register</h1>
<form action="?/login" method="post" use:enhance>
    <label>
        Username
        <input
                class="mt-1 rounded-md border border-gray-300 bg-white px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-2 focus:ring-blue-500 focus:outline-none"
                name="username"
        />
    </label>
    <label>
        Password
        <input
                class="mt-1 rounded-md border border-gray-300 bg-white px-3 py-2 shadow-sm focus:border-blue-500 focus:ring-2 focus:ring-blue-500 focus:outline-none"
                name="password"
                type="password"
        />
    </label>
    <button class="rounded-md bg-blue-600 px-4 py-2 text-white transition hover:bg-blue-700"
    >Login
    </button
    >
    <button
            class="rounded-md bg-blue-600 px-4 py-2 text-white transition hover:bg-blue-700"
            formaction="?/register"
    >Register
    </button
    >
</form>
<p style="color: red">{form?.message ?? ''}</p>
