📌 Tracker are configured as discord webhook, hooking to a forum channel. \
Plots will be tracked as individual thread in the channel with the first *Layout* message being the plot's information.

<img width="420" title="Plot-System Tracker Thread" alt="Plot-System Tracker Thread" src="https://github.com/user-attachments/assets/5bbfb670-7c4a-4e6b-b659-1621e1c64194"/>

<img width="420" alt="Screenshot From 2025-07-10 18-59-17" src="https://github.com/user-attachments/assets/82e18b6e-c901-4570-83e0-b0dfe88f5e18" />

> Note that plot that has never been claimed by anybody before will not be tracked.

- Plot histories can be seen at the layout message of each plot forum
- In the forum, user can claim or abandon the plot. Reclaiming abandoned plot is also possible
- Claimed plot will have an embed message sent to the thread with interaction buttons to help the claim's owner with their plot
- Quick tips for the plot's owner can be seen by clicking the help button



## Tracked Information

Tracked status are hard-coded and are handled specifically by their use cases.

| ⚪ On Going | 🟡 Finished | 🟢 Approved | 🔴 Rejected | 🟣 Abandoned | 🔵 Archived |
| ----------- | ----------- | ----------- | ----------- | ------------ | ----------- |

## Review Process

Reviewed plot can store a feedback message which can be provided by the API (e.g., by listening to in-game message and feed it to the API)

It is more encourage to format the review into markdown format and provide additional image for said review. \
This is possible using the slash command: **`/review`**.

<img width="480" alt="Reviews notification" src="https://github.com/user-attachments/assets/1e266008-a8f4-413f-a555-544133120ad8" /> 

---

Reviewing each plot can be done in 2 methods:

### As a private button

**`/`review edit** **`id`**: Edit new private feedback to the given plot **`id`**. \
Using the slash command will trigger an interactive event to provide the feedback message.

<table>
  <tr>
    <th>Feedback Review</th>
    <th>Approved Review</th>
    <th>Rejected Review</th>
  </tr>
  <tr>
    <td><img height="128" alt="Feedback Review" src="https://github.com/user-attachments/assets/08c813e1-a22a-44df-96eb-728e539f874f" /></td>
    <td><img height="128" alt="Approved Plot" src="https://github.com/user-attachments/assets/d255978b-9f78-4c23-b004-6b4269816343" /></td>
    <td><img height="128" alt="Rejected Plot" src="https://github.com/user-attachments/assets/cb671b6b-1f87-482b-b630-ca4197514cf1" /></td>
  </tr>
</table>

One private "Feedback Review" can be added to each claim as a button.

The review can be added at any time, which will display in different style depending on the plot's status.

> [!CAUTION]
> Private review will **NOT** be functional if the claim's owner does not have their discord account linked. \
> The button can only be interacted by the owner which reply an ephemeral (private) message to user.
>
> <img width="428" alt="Rejected Plot with review" src="https://github.com/user-attachments/assets/82738ee6-263a-4d16-8ae8-60047168072f" />

### As a public review

**`/`review edit** **`id`**: Send a review **publicly** in the plot's tracking thread

> [!IMPORTANT]
> Identical to providing private review but the message will be sent instantly after completing the slash command. \
> May be use case-by-case by the reviewer's choice, or for people who does not have their discord account linked.

### Archiving a Plot

Completed plot can be mark as archived which will lock the thread and all of its interactions.

> [!NOTE]
> Currently archiving a plot require one or more archival image to be attached.
>
> <img width="360" alt="Archived Thread" src="https://github.com/user-attachments/assets/4dd7f3b0-f675-45f1-a3c4-c78764bbd3ff" />

**`/`review archive** **`id`** **`override?`**: Archive the given plot ID and edit the plot status as archived

- Interactive response will be sent to ask for an image attachment
        
- After successfully archived the plot, a showcase option will pop up
        
- If showcase channel and webhook is configured, will prompt whether to showcase the plot to its channel.

---

## Manual Control

🔵 **`/`plotctl archive** **`id`** **`override`**

Attach images to plot and mark as archived 


🔵 **`/`plotctl fetch** **`id`** **`override` `status?`**

Manually fetch/update plot to a new status


🟡 **`/`plotctl showcase** **`id`**

Showcase a plot ID required the plot to be archived first


🔴 **`/`plotctl delete** **`id`**

Delete a plot ID from being tracked by the system


---


