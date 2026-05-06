<script>
  import user1 from '$lib/assets/user1.jpg';
  import user2 from '$lib/assets/user2.jpg';
  import user3 from '$lib/assets/user3.jpg';
  import user4 from '$lib/assets/user4.jpg';

  const users = [
    {
      id: 3,
      image: user1,
      name: "Besique Monroe",
      role: "Administrator",
      date: "Sep 28, 2022",
      status: "Active",
      color: "bg-green-100 text-green-700"
    },
    {
      id: 7,
      image: user2,
      name: "James Cavier",
      role: "Author",
      date: "Sep 28, 2022",
      status: "Active",
      color: "bg-green-100 text-green-700"
    },
    {
      id: 12,
      image: user3,
      name: "Elvis Son",
      role: "Editor",
      date: "Sep 28, 2022",
      status: "Suspended",
      color: "bg-yellow-100 text-yellow-700"
    },
    {
      id: 66,
      image: user4,
      name: "Dana White",
      role: "Administrator",
      date: "Sep 28, 2022",
      status: "Inactive",
      color: "bg-red-100 text-red-700"
    }
  ];
</script>

<div class="max-w-5xl mx-auto mt-10 bg-white rounded-md shadow-xl border border-gray-200 overflow-hidden">

 
  <div class="flex items-center justify-between p-6">
    <div>
      <h1 class="text-2xl font-bold text-gray-800">User Accounts</h1>
      <p class="text-sm text-gray-500">View accounts of registered users</p>
    </div>

    <button class="bg-blue-600 hover:bg-blue-700 text-white px-5 py-2 rounded-md">
      CSV
    </button>
  </div>

 
  <table class="w-full text-left">

    <thead class="bg-blue-600 text-white uppercase text-sm">
      <tr>
        <th class="px-6 py-4">ID</th>
        <th class="px-6 py-4">Full Name</th>
        <th class="px-6 py-4">User Role</th>
        <th class="px-6 py-4">Created At</th>
        <th class="px-6 py-4">Status</th>
      </tr>
    </thead>

    <tbody>
      {#each users as user}
        <tr class="border-b border-gray-200 hover:bg-gray-50">

          <!-- ID -->
          <td class="px-6 py-5 text-gray-700">
            {user.id}
          </td>

          
          <td class="px-6 py-5">
            <div class="flex items-center gap-3">
              <img
                src={user.image}
                alt="user"
                class="w-10 h-10 rounded-full object-cover"
              />

              <span class="font-medium text-gray-800">
                {user.name}
              </span>
            </div>
          </td>

         
          <td class="px-6 py-5 text-gray-600">
            {user.role}
          </td>

      
          <td class="px-6 py-5 text-gray-600">
            {user.date}
          </td>

         
          <td class="px-6 py-5">
            <span class={`px-4 py-1 rounded-full text-sm ${user.color}`}>
              {user.status}
            </span>
          </td>

        </tr>
      {/each}
    </tbody>

  </table>
</div>