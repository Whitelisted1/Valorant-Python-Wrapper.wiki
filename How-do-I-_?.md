<details><summary>Listen for presence updates</summary>

**Last updated v0.1.0**

This listens for all presence updates done by friends (ex. in game score updates)

```python
from valorant import Session
from valorant.social.updateTypes.presenceUpdate import PresenceUpdate
import xml.etree.ElementTree as ET
import time

session = Session()


def presence_callback(presence: PresenceUpdate):
    if presence.is_unavailable:
        print(f"{presence.from_user.get_name():^20} | OFFLINE")
        return

    print(f"{presence.from_user.get_name():^20} | {presence.current_state:^7} | {(str(presence.ally_team_score) + ' - ' + str(presence.enemy_team_score)):^8} | "
          f"{presence.queue_ID:^13} | {presence.from_user.rank.to_string():^10} | {('Level ' + str(presence.from_user.account_level)):^10}")


def other_callback(data: ET.Element):
    if isinstance(data, PresenceUpdate):
        return

    print(data)


session.social.start_listening()
session.social.add_callback(other_callback)
session.social.add_callback(presence_callback, "presence")

print("Started Listening")

# do some other task
time.sleep(9999)

```

</details>


<details><summary>Get all items in the local account's shop</summary>

**Last updated v0.1.0**

This fetches all items in the local account's current shop. You can access the item ID, cost, etc with this.

```python
from valorant import Session

session = Session()

store = session.store.get_storefront()

for item in store.daily_shop:
    print(item.item_ID, item.cost)

for item in store.accessory_shop:
    print(item.item_ID, item.cost)

for bundle in store.bundles:
    print("---", bundle.bundle_ID, bundle.bundle_price, "---")
    for item in bundle.items:
        print(item.item_ID, item.amount, item.item_type)

```

</details>

<details><summary>Get the local accounts's party</summary>

**Last updated v0.1.0**

Fetches the local account's current party, allowing you to generate party codes, get the users, etc.

```python
from valorant import Session

session = Session()
local_account = session.get_local_account()

party = local_account.get_party()

print(party.users)
print(party.generate_party_code())
print(party.party_ID)

```

</details>

<details><summary>Get a player's rank history</summary>

**Last updated v0.1.0**

Fetches a player's rank history

```python
from valorant import Session

session = Session()
local_account = session.get_local_account()

# returns newest updates first in the list
# works on any user
comp_updates = local_account.get_competitive_updates(end=20)

for update in comp_updates:
    print(f"{update.before_rank.to_string()} -> {update.after_rank.to_string()}")

```

</details>

<details><summary>Get a player by puuid</summary>

**Last updated v0.1.0**

Gets a player by their puuid

```python
from valorant import Session
from valorant.user.user import User

session = Session()

USER_PUUID = "93a19874-bb75-51e0-abf6-f23695cb1ebc"
user = User(session, USER_PUUID)

print(user.get_name())

```

</details>