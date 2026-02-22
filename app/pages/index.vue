<script setup lang="ts"></script>

<template>
	<UDashboardPanel>
		<template #header>
			<UDashboardNavbar title="Dashboard">
				<template #leading>
					<UDashboardSidebarCollapse />
				</template>
			</UDashboardNavbar>

			<UDashboardNavbar class="h-10">
				<div>This is Dashboard</div>
			</UDashboardNavbar>

			<UContainer>
				<div>hello</div>
			</UContainer>
		</template>
	</UDashboardPanel>
</template>
