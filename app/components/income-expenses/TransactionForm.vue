<script setup lang="ts">
import * as z from 'zod'
import type { FormSubmitEvent } from '@nuxt/ui'
import {
	CalendarDate,
	today,
	getLocalTimeZone,
	toCalendar,
	BuddhistCalendar,
	type DateValue
} from '@internationalized/date'

const TYPES = ['Income', 'Expense'] as const
const TYPE_OPTIONS = [...TYPES]

const date = toCalendar(today(getLocalTimeZone()), new BuddhistCalendar())

const schema = z.object({
	name: z.string({ error: 'Name is required' }).trim().min(1, 'Invalid Name'),
	amount: z.coerce.number({ error: 'Amount must be a number' }).min(0, 'Amount must be at least 0'),
	type: z.enum(TYPES, { error: 'Please select a type' }),
	date: z
		.custom((val) => val instanceof CalendarDate, { message: 'Date is required' })
		.transform((val) => val as CalendarDate)
})

type Schema = z.infer<typeof schema>

const state = reactive<Partial<Schema>>({
	date: date
})

const dateValue = computed({
	get: () => state.date as DateValue | undefined,
	set: (val) => {
		state.date = val as CalendarDate | undefined
		nextTick(() => form.value?.validate({ name: 'date', silent: true }))
	}
})

const form = useTemplateRef('form')

const toast = useToast()
async function onSubmit(event: FormSubmitEvent<Schema>) {
	toast.add({ title: 'Success', description: 'The form has been submitted.', color: 'success' })
	console.log(event.data)
}
function onClear() {
	Object.assign(state, { name: undefined, amount: undefined, type: undefined, date: date })
	form.value?.clear()
}
</script>

<template>
	<UForm ref="form" :state="state" :schema="schema" class="w-full" @submit="onSubmit">
		<UPageCard variant="subtle">
			<div class="grid grid-cols gap-4">
				<UFormField label="Particulars" name="name" required>
					<UInput v-model="state.name" class="w-full" />
				</UFormField>

				<div class="grid grid-cols-3 gap-2">
					<UFormField label="Amount" name="amount" class="" required>
						<UInput v-model="state.amount" class="w-full" />
					</UFormField>

					<UFormField label="Type" name="type" required>
						<USelect v-model="state.type" :items="TYPE_OPTIONS" placeholder="Select a Type" class="w-full" />
					</UFormField>

					<UFormField label="Date" name="date" required>
						<UInputDate v-model="dateValue" locale="th-TH-u-ca-buddhist" class="w-full">
							<template #trailing>
								<UPopover arrow>
									<UButton color="neutral" variant="link" size="sm" icon="i-lucide-calendar" class="px-0" />
									<template #content>
										<UCalendar v-model="dateValue" locale="th-TH-u-ca-buddhist" class="p-2" />
									</template>
								</UPopover>
							</template>
						</UInputDate>
					</UFormField>
				</div>
			</div>

			<div class="flex justify-end gap-2">
				<UButton type="submit"> Submit </UButton>
				<UButton variant="outline" @click="onClear"> Clear </UButton>
			</div>
		</UPageCard>
	</UForm>
</template>
