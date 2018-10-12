Our components are organised as follows:

- Root
    - `App`
        - `NavBar`
        - `(main component goes here)`
        - `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

- `/`
    - `Splash`
- `/login`
    - `SessionForm`
- `/signup`
    - `SessionForm`
- `/channels`
    - `ChannelIndex`
        - `ChannelIndexItem`
- `/channels/:channelId`
   - `ChannelComponent`
      - `MessageComponent`
- `/channels/new`
   - `ChannelForm`
- `/channels/:channelId/edit`
   - `ChannelForm`