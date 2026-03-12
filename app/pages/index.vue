<script setup lang="ts"></script>

<template>
	<UDashboardPanel>
		<template #header>
			<UDashboardNavbar title="Dashboard">
				<template #leading>
					<UDashboardSidebarCollapse />
				</template>
			</UDashboardNavbar>

			<!-- <UDashboardNavbar :toggle="false" class="h-10">
				<div>This is index</div>
			</UDashboardNavbar> -->
			<UDashboardToolbar>
				<template #left>
					<div>This is index</div>
				</template>
			</UDashboardToolbar>
		</template>

		<template #body>
			<UContainer>
				<div>hello</div>
			</UContainer>
		</template>
	</UDashboardPanel>
</template>
