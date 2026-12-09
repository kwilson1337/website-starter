<template>
    <ul class="recusive-sub-menu" :class="{ '--is-last': isLastOfType }">
        <li
            v-for="(link, index) in menuItems"
            :key="link.title"
            class="recusive-sub-menu__sub-link"
            :class="{ 'is-open': openIndex === index }"
            @keydown.escape.stop="closeMenu(index)"
            @focusout="handleFocusOut($event, index)"
        >
            <div class="recusive-sub-menu__item-row">
                <NuxtLink :to="link.url" @click="blurLinkOnClick">
                    {{ link.title }}
                </NuxtLink>

                <!-- Dedicated toggle button for keyboard & screen reader users -->
                <button
                    v-if="link.subLinks"
                    type="button"
                    class="recusive-sub-menu__toggle"
                    :aria-expanded="openIndex === index"
                    :aria-controls="getSubmenuId(index)"
                    :aria-label="`Toggle ${link.title} submenu`"
                    @click="toggleMenu(index)"
                >
                    <MdiIcon icon="mdiChevronDown" aria-hidden="true" />
                </button>
            </div>

            <RecursiveSubMenu
                v-if="link.subLinks"
                :id="getSubmenuId(index)"
                :menu-items="link.subLinks"
            />
        </li>
    </ul>
</template>

<script setup>
import { ref, useId } from 'vue'

defineProps({
  menuItems: {
    type: Array,
    default: () => []
  },
  isLastOfType: {
    type: Boolean,
    default: false
  }
})

const baseId = useId()
const openIndex = ref(null)

const getSubmenuId = (index) => `${baseId}-submenu-${index}`

const toggleMenu = (index) => {
  openIndex.value = openIndex.value === index ? null : index
}

const closeMenu = (index) => {    
  if (openIndex.value === index) {
    openIndex.value = null
  }
}

// Close the submenu when keyboard focus tabs completely outside this <li>
const handleFocusOut = (event, index) => {
  if (!event.currentTarget.contains(event.relatedTarget)) {
    closeMenu(index)
  }
}

const blurLinkOnClick = ($event) => {
  $event.currentTarget.blur()
  openIndex.value = null
}
</script>

<style lang="scss">
.recusive-sub-menu {
  list-style: none;
  margin: 0;
  padding: 0;
  position: absolute;
  top: 100%;
  left: 0;
  min-width: rem(150);
  visibility: hidden;
  opacity: 0;
  border-radius: $border-radius;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  z-index: 100;
  
  &__item-row {
    display: flex;
    align-items: stretch;
    background-color: $color1;
    transition: $transition;

    &:hover {
      background-color: $color3;

      a,
      .recusive-sub-menu__toggle {
        color: $color1;
      }
    }
  }

  a {
    flex: 1;
    color: $color3;
    text-decoration: none;
    font-size: rem(18);
    padding: rem(8) rem(16);
    display: flex;
    align-items: center;

    &:focus-visible {
      outline: 2px solid currentColor;
      outline-offset: -3px;
    }
  }

  &__toggle {
    background: transparent;
    border: none;
    color: $color3;
    padding: 0 rem(12);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;

    &:focus-visible {
      outline: 2px solid currentColor;
      outline-offset: -3px;
    }

    svg {
      transition: $transition;
    }
  }

  &__sub-link {
    position: relative;
    display: block;

    &:first-of-type > .recusive-sub-menu__item-row {
      border-top-left-radius: 4px;
      border-top-right-radius: 4px;
    }

    &:last-of-type > .recusive-sub-menu__item-row {
      border-bottom-left-radius: 4px;
      border-bottom-right-radius: 4px;
    }

    > .recusive-sub-menu {
      top: 0;
      right: 100%;
      left: unset;
      margin-left: 0;

      .recusive-sub-menu__item-row {
        background-color: darken($color1, 5%);

        &:hover {
            background-color: $color3;
        }
      }
    }

    /* Open on mouse hover OR when toggled open via keyboard/click */
    &:hover,
    &.is-open {
      > .recusive-sub-menu__item-row svg {
        transform: rotate(90deg);
      }

      > .recusive-sub-menu {
        opacity: 1;
        visibility: visible;
      }
    }
  }
}
</style>
