<script lang="ts">
  import type { BaseUrl } from "@http-client";

  import isEqual from "lodash/isEqual";

  import config from "@app/lib/config";
  import { selectedSeed } from "./SeedSelector";
  import { closeFocused } from "@app/components/Popover.svelte";
  import { push } from "@app/lib/router";

  import DropdownList from "@app/components/DropdownList.svelte";
  import DropdownListItem from "@app/components/DropdownList/DropdownListItem.svelte";
  import Icon from "@app/components/Icon.svelte";
  import Popover from "@app/components/Popover.svelte";

  export let baseUrl: BaseUrl;

  let expanded: boolean = false;

  function selectSeed(seed: BaseUrl) {
    closeFocused();
    selectedSeed.set(seed);
    void push({
      resource: "nodes",
      params: { baseUrl: seed, repoPageIndex: 0 },
    });
  }
</script>

<style>
  .container {
    justify-content: space-between;
    width: 100%;
  }
  .popover {
    display: flex;
    flex-direction: column;
  }

  .flex-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
  }

  .target {
    display: flex;
    flex-direction: row;
    gap: 0.5rem;
    max-width: 19.5rem;
  }

  @media (max-width: 1010.98px) {
    .target {
      max-width: 10rem;
    }
    .container {
      justify-content: flex-start;
    }
  }

  @media (max-width: 719.98px) {
    .target {
      max-width: 14.5rem;
    }
  }
</style>

<div class="global-flex-item container" style:width="100%">
  <Popover
    bind:expanded
    popoverPositionTop="2.5rem"
    popoverPadding="0.25rem"
    popoverBorderRadius="var(--border-radius-small)">
    <div class="target" slot="toggle" title="Preferred seed">
      <div class="txt-medium txt-semibold txt-overflow">
        {baseUrl.hostname}
      </div>
    </div>

    <svelte:fragment slot="popover">
      <div style:width="16rem">
        <div class="popover" style:padding-top="0.25rem">
          <DropdownList items={config.preferredSeeds}>
            <DropdownListItem
              style="height: 2.5rem"
              on:click={() => selectSeed(item)}
              slot="item"
              selected={isEqual(baseUrl, item)}
              let:item>
              <div class="flex-wrapper">
                <div class="global-flex-item txt-overflow">
                  <Icon name="seedling" />
                  <div class="txt-overflow">{item.hostname}</div>
                </div>
              </div>
            </DropdownListItem>
          </DropdownList>
        </div>
      </div>
    </svelte:fragment>
  </Popover>
</div>
