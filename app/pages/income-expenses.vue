<script setup lang="ts"></script>

<template>
	<UDashboardPanel>
		<template #header>
			<UDashboardNavbar title="Income & Expense">
				<template #leading>
					<UDashboardSidebarCollapse />
				</template>
			</UDashboardNavbar>

			<!-- <UDashboardToolbar>
				<template #left>
					<div>This is income expense</div>
				</template>
			</UDashboardToolbar> -->
		</template>

		<template #body>
			<!-- <div class="flex flex-col gap-4 sm:gap-6 lg:gap-12 w-full lg:max-w-2xl mx-auto"> -->
			<div class="flex flex-col gap-4 sm:gap-6 lg:gap-12 w-full lg:max-w-2xl">
				<IncomeExpensesTransactionForm></IncomeExpensesTransactionForm>
			</div>
			<div class="flex flex-1 min-h-[500px]">
				<IncomeExpensesTransactionTable></IncomeExpensesTransactionTable>
			</div>
		</template>
	</UDashboardPanel>
</template>
