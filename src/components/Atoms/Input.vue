<template>
  <!-- ATOM: Temel form inputu -->
  <input
    :type="type"
    :placeholder="placeholder"
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)"
    :class="['w-full p-3 border border-gray-300 rounded-lg focus:ring-pink-500 focus:border-pink-500 transition', inputClasses]"
  />
</template>

<script>
export default {
  props: {
    type: {
      type: String,
      default: 'text'
    },
    placeholder: String,
    modelValue: [String, Number],
    inputClasses: String
  },
  emits: ['update:modelValue']
}
</script>