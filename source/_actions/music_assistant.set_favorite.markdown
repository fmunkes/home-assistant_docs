---
title: "Set favorite"
action: music_assistant.set_favorite
domain: music_assistant
description: "Likes or dislikes an item in Music Assistant, or clears its favorite state."
related_actions:
  - music_assistant.search
  - music_assistant.get_library
---

Use this action to like or dislike an item in Music Assistant, or to clear its favorite state. An item can be, for example, a track, an album, an artist, or a playlist.

{% include actions/ui_header.md %}

To use this action from an automation or a script:

1. Go to {% my automations title="**Settings** > **Automations & scenes**" %}.
2. Open an existing automation or script, or select **Create automation** > **Create new automation**.
3. If you're setting up a new automation, add a trigger in the **When** section. Scripts don't need a trigger. They run when something else calls them.
4. In the **Then do** section, select **Add action**.
5. From the search box, search for and select **Music Assistant: Set favorite**.
6. Fill in the options you want to use.
7. Select **Save**.

This action does not support targets. In the UI, you are not prompted to choose an area, device, entity, or label. You select the Music Assistant instance through the **Music Assistant instance** option instead.

### Options in the UI

{% options_ui %}
Music Assistant instance:
  description: The Music Assistant instance to use.
Media ID:
  description: The URI of the item, for example from the [Search Music Assistant](/actions/music_assistant.search/) or [Get library items](/actions/music_assistant.get_library/) action.
Favorite state:
  description: The favorite state to give the item. Select **Like**, **Dislike**, or **Clear**. **Clear** removes a like or a dislike.
Username:
  description: Set the favorite state for this Music Assistant user. When omitted, it is set for the Home Assistant user who started the action, if that user is linked to a Music Assistant user. If there is no linked user, the action runs as the default account.
{% endoptions_ui %}

{% include actions/yaml_header.md %}

In YAML, refer to this action as `music_assistant.set_favorite`. A basic example looks like this:

{% example %}
action: |
  action: music_assistant.set_favorite
  data:
    config_entry_id: 01JEXNDHT21V0BHJXM7A5SZANV
    media_id: spotify://track/4uLU6hMCjMI75M1A2tKUQC
    state: like
{% endexample %}

### Options in YAML

{% options_yaml %}
config_entry_id:
  description: The ID of the Music Assistant instance to use. Select the instance from the dropdown in the visual editor, then switch to YAML to read the value.
  required: true
  type: string
media_id:
  description: The URI of the item, for example from the [Search Music Assistant](/actions/music_assistant.search/) or [Get library items](/actions/music_assistant.get_library/) action.
  required: true
  type: string
state:
  description: The favorite state to give the item. Use `like`, `dislike`, or `clear`. `clear` removes a like or a dislike.
  required: true
  type: string
username:
  description: Set the favorite state for this Music Assistant user. When omitted, it is set for the Home Assistant user who started the action, if that user is linked to a Music Assistant user. If there is no linked user, the action runs as the default account.
  required: false
  type: string
{% endoptions_yaml %}

## Good to know

- Liking an item also adds it to your Music Assistant library.
- Podcast episodes can't be liked or disliked.
- This action requires Music Assistant server version 2.11 or later.
- Setting the favorite state for a specific Music Assistant user requires Music Assistant server version 2.12 or later. On older versions, the action runs as the default account when you omit the username.

{% include actions/try_it.md %}

{% include actions/more_examples.md %}

### Automation: like the current track by voice

Tell your voice assistant that you love a song, and the track playing on the kitchen speaker is liked.

- **Trigger**: Sentence
  - **Sentence**: `I love this song`
- **Condition**: State
  - **Entity**: Kitchen speaker
  - **State**: Playing
- **Action**: Set favorite
  - **Music Assistant instance**: your Music Assistant instance
  - **Media ID**: `{{ state_attr('media_player.kitchen_speaker', 'media_content_id') }}`
  - **Favorite state**: Like

{% details "YAML example for liking the current track by voice" %}

{% example %}
automation: |
  alias: "Like the current track by voice"
  triggers:
    - trigger: conversation
      command: "I love this song"
  conditions:
    - condition: state
      entity_id: media_player.kitchen_speaker
      state: "playing"
  actions:
    - action: music_assistant.set_favorite
      data:
        config_entry_id: 01JEXNDHT21V0BHJXM7A5SZANV
        media_id: >
          {{ state_attr('media_player.kitchen_speaker', 'media_content_id') }}
        state: like
{% endexample %}

{% enddetails %}

### Script: dislike the current track and skip it

Start this script from a dashboard button when you don't want to hear a track again. It dislikes the track and continues with the next one.

- **Action**: Set favorite
  - **Music Assistant instance**: your Music Assistant instance
  - **Media ID**: `{{ state_attr('media_player.kitchen_speaker', 'media_content_id') }}`
  - **Favorite state**: Dislike
- **Action**: Next track
  - **Target**: Kitchen speaker

{% details "YAML example for disliking the current track and skipping it" %}

{% example %}
script: |
  alias: "Dislike and skip"
  sequence:
    - action: music_assistant.set_favorite
      data:
        config_entry_id: 01JEXNDHT21V0BHJXM7A5SZANV
        media_id: >
          {{ state_attr('media_player.kitchen_speaker', 'media_content_id') }}
        state: dislike
    - action: media_player.media_next_track
      target:
        entity_id: media_player.kitchen_speaker
{% endexample %}

{% enddetails %}

{% include actions/stuck.md %}

{% include actions/related.md %}
