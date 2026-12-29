<script lang="ts">
  import { goto } from "$app/navigation";
  import { page } from "$app/state";
  import { createQuery } from "@tanstack/svelte-query";

  import type { Loginstate } from "#lib/interfaces/Loginstate.js";

  import AddGroupPanel from "#lib/components/action-modals/AddGroupPanel.svelte";
  import DeleteGroupDialog from "#lib/components/action-modals/DeleteGroupDialog.svelte";
  import EditGroupPanel from "#lib/components/action-modals/EditGroupPanel.svelte";
  import ImportGroupMembersPanel from "#lib/components/action-modals/ImportGroupMembersPanel.svelte";
  import Button from "#lib/components/Button.svelte";
  import LoadingIndicator from "#lib/components/LoadingIndicator.svelte";
  import MainPageContainer from "#lib/components/MainPageContainer.svelte";
  import TopBar from "#lib/components/TopBar.svelte";
  import { siteName } from "#lib/config.js";
  import { getResourceContext } from "#lib/resources.js";

  const { groups } = getResourceContext();

  const accountQuery = createQuery<Loginstate>(() => ({
    queryKey: ["v1.0", "account"],
  }));
  let adminOrSuperuser = $derived(
    accountQuery.data?.role === "administrator" ||
      accountQuery.data?.role === "superuser",
  );
</script>

<TopBar />
<MainPageContainer>
  {#if page.state.action?.name === "add-group"}
    <AddGroupPanel />
  {:else if page.state.action?.name === "change-group"}
    {const group = $derived(groups.current?.get(page.state.action.groupId))}
    {#if group !== undefined}
      <EditGroupPanel {group} groupId={page.state.action.groupId} />
    {/if}
  {:else if page.state.action?.name === "delete-group"}
    {const group = $derived(groups.current?.get(page.state.action.groupId))}
    {#if group !== undefined}
      <DeleteGroupDialog {group} groupId={page.state.action.groupId} />
    {/if}
  {:else if page.state.action?.name === "import-group-members"}
    {const group = $derived(groups.current?.get(page.state.action.groupId))}
    {#if group !== undefined}
      <ImportGroupMembersPanel {group} groupId={page.state.action.groupId} />
    {/if}
  {/if}

  <h1>{`${siteName} - Uživatelské skupiny`}</h1>
  {#if adminOrSuperuser}
    <Button
      green
      icon="plus"
      onclick={(): void => {
        void goto("", {
          shallow: true,
          state: { action: { name: "add-group" } },
        });
      }}
    >
      Přidat
    </Button>
  {/if}
  {#if groups.current === undefined}
    <LoadingIndicator />
  {:else}
    {#each groups.current as [id, group] (id)}
      <br />
      <h3 class={{ public: id === "00000000-0000-0000-0000-000000000000" }}>
        {group.name}
      </h3>
      {#if adminOrSuperuser}
        <Button
          cyan
          icon="pencil"
          onclick={(): void => {
            void goto("", {
              shallow: true,
              state: {
                action: {
                  groupId: id,
                  name: "change-group",
                },
              },
            });
          }}
        >
          Upravit
        </Button>
        {#if id !== "00000000-0000-0000-0000-000000000000"}
          <Button
            icon="trash-empty"
            onclick={(): void => {
              void goto("", {
                shallow: true,
                state: {
                  action: {
                    groupId: id,
                    name: "delete-group",
                  },
                },
              });
            }}
            red
          >
            Smazat
          </Button>
          <Button
            icon="user-plus"
            onclick={(): void => {
              void goto("", {
                shallow: true,
                state: {
                  action: {
                    groupId: id,
                    name: "import-group-members",
                  },
                },
              });
            }}
          >
            Importovat ze SkautISu
          </Button>
        {/if}
      {/if}
      {#if id !== "00000000-0000-0000-0000-000000000000"}
        <br />
        <span>
          {`Uživatelů: ${group.count.toString()}`}
        </span>
      {/if}
    {/each}
  {/if}
</MainPageContainer>

<style>
  .public {
    font-style: italic;
  }

  h3 {
    display: inline-block;
    margin-bottom: 10px;
    margin-right: 15px;
    margin-top: 1.9em;
  }
</style>
