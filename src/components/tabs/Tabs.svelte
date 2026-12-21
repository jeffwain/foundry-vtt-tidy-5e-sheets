<script lang="ts">
  import { CONSTANTS } from 'src/constants';
  import { FoundryAdapter } from 'src/foundry/foundry-adapter';
  import { settings } from 'src/settings/settings.svelte';
  import type { Tab, OnTabSelectedFn } from 'src/types/types';
  import { error } from 'src/utils/logging';
  import { observeResize } from 'src/features/resize-observation/attachments';
  import { getContext, onMount, tick, untrack, type Snippet } from 'svelte';
  import type { ClassValue } from 'svelte/elements';
  import { SvelteSet } from 'svelte/reactivity';

  export type TabStripInfo = Pick<
    Tab,
    'id' | 'title' | 'iconClass' | 'itemCount' | 'attributes'
  >;

  interface Props {
    tabs: TabStripInfo[];
    selectedTabId?: string | undefined;
    extraTabs?: SvelteSet<string>;
    cssClass?: ClassValue;
    tabCssClass?: ClassValue;
    orientation?: 'horizontal' | 'vertical';
    onTabSelected?: (selectedTab: TabStripInfo) => void;
    tabEnd?: Snippet;
    sheet?: any;
    tabContext?: Record<string, any>;
    showIcons?: boolean;
    shrinkToFit?: boolean;
  }

  let {
    tabs,
    selectedTabId = $bindable(),
    extraTabs,
    cssClass,
    tabCssClass,
    orientation = 'horizontal',
    onTabSelected,
    tabEnd,
    sheet,
    tabContext = {},
    showIcons = true,
    shrinkToFit = false,
  }: Props = $props();

  const onTabSelectedContextFn = getContext<OnTabSelectedFn>(
    CONSTANTS.SVELTE_CONTEXT.ON_TAB_SELECTED,
  );

  let nav: HTMLElement;

  function onTabClicked(
    event: MouseEvent & { currentTarget: HTMLElement },
    tab: TabStripInfo,
  ) {
    if (settings.value?.truesight) {
      if (extraTabs && event.ctrlKey && selectedTabId !== tab.id) {
        extraTabs.add(tab.id);
        return;
      }
    }

    selectTab(tab);
  }

  function selectTab(tab: TabStripInfo) {
    if (
      !tab ||
      (sheet?.element && !FoundryAdapter.onTabSelecting(sheet, tab.id))
    ) {
      return;
    }

    extraTabs?.clear();

    selectedTabId = tab.id;
    onTabSelectedContextFn?.(tab.id);
    onTabSelected?.(tab);
  }

  function onKeyDown(ev: KeyboardEvent, i: number) {
    switch (ev.key) {
      case 'ArrowRight':
      case 'ArrowDown': {
        ev.preventDefault();
        const nextTab = tabs[(i + 1) % tabs.length];
        selectTab(nextTab);
        setTimeout(() => {
          nav
            .querySelector<HTMLElement>(`[data-tab-id='${nextTab.id}']`)
            ?.focus();
        });
        break;
      }
      case 'ArrowLeft':
      case 'ArrowUp': {
        ev.preventDefault();
        const previousTab = tabs.at(i - 1);
        if (previousTab) {
          selectTab(previousTab);
          setTimeout(() => {
            nav
              .querySelector<HTMLElement>(`[data-tab-id='${previousTab.id}']`)
              ?.focus();
          });
        }
        break;
      }
    }
  }

  const localize = FoundryAdapter.localize;

  $effect(() => {
    if (!tabs.some((tab) => tab.id === selectedTabId)) {
      selectTab(tabs[0]);
    }
  });

  let itemCountContext = $derived({ ...tabContext, document: sheet.document });

  let compactTabs = $state(false);
  let clippedTabIds = new SvelteSet<string>();
  let defaultGapSizePx = 0;

  function updateCompact() {
    if (!nav) {
      return;
    }

    const style = getComputedStyle(nav);
    if (!compactTabs) {
      defaultGapSizePx = parseFloat(style.columnGap) || 0;
    }

    const tabElements = Array.from(nav.children) as HTMLElement[];
    const labelsWidth = tabElements.reduce(
      (sum, el) => sum + el.scrollWidth, // the full width
      0,
    );
    const neededWidth =
      labelsWidth + defaultGapSizePx * Math.max(tabElements.length - 1, 0);
    const availableWidth =
      nav.clientWidth -
      parseFloat(style.paddingInlineStart) -
      parseFloat(style.paddingInlineEnd);

    compactTabs = neededWidth > availableWidth;

    // Wait for the tabs to render before clipping.
    tick().then(updateClippedTabs);
  }

  function updateClippedTabs() {
    clippedTabIds.clear();
    if (!compactTabs || !nav) {
      return;
    }

    for (const el of nav.querySelectorAll<HTMLElement>('[data-tab-id]')) {
      if (el.scrollWidth > el.clientWidth && el.dataset.tabId) {
        clippedTabIds.add(el.dataset.tabId);
      }
    }
  }

  // Account for tabs changing from world / settings changes.
  $effect(() => {
    if (shrinkToFit && tabs) {
      untrack(updateCompact);
    }
  });
</script>

<div
  role="tablist"
  class={[
    'tidy-tabs',
    cssClass,
    { vertical: orientation === 'vertical', compactTabs },
  ]}
  bind:this={nav}
  {@attach shrinkToFit && observeResize(updateCompact)}
>
  {#each tabs as tab, i (tab.id)}
    {const title = $derived(localize(tab.title))}
    <svelte:boundary
      onerror={(e) => {
        error('An error occurred while rendering a tab', false, {
          tab,
          error: e,
        });
      }}
    >
      {const tabIsSelected =
        $derived(tab.id === selectedTabId || extraTabs?.has(tab.id))}
      {const tabindex = $derived(tabIsSelected ? 0 : -1)}
      {const itemCount = $derived(tab.itemCount?.(itemCountContext) ?? 0)}
      <!-- svelte-ignore a11y_missing_attribute -->
      <a
        class={[
          CONSTANTS.TAB_OPTION_CLASS,
          {
            active: tabIsSelected,
            clipped: clippedTabIds.has(tab.id),
            ['first-tab']: i === 0,
            ['no-border-on-last-tab']: !tabEnd && i === tabs.length - 1,
          },
          tabCssClass,
          showIcons && tab.iconClass ? 'icon-start' : undefined,
        ]}
        data-tab-id={tab.id}
        role="tab"
        aria-selected={tabIsSelected}
        onclick={(ev) => onTabClicked(ev, tab)}
        onkeydown={(ev) => onKeyDown(ev, i)}
        {tabindex}
        {title}
      >
        {#if showIcons && tab.iconClass}
          <i class={['tab-icon', tab.iconClass]}></i>
        {/if}

        <span class="tab-title">{title}</span>

        {#if itemCount > 0}
          <span class="tab-title-count font-label-medium theme-dark"
            >{itemCount}</span
          >
        {/if}
      </a>
    </svelte:boundary>
  {/each}
  {@render tabEnd?.()}
</div>
