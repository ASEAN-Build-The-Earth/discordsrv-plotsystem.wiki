# Discord Tracker

📌 Tracker for all created plot ID

<img width="420" title="Plot-System Tracker Thread" alt="Plot-System Tracker Thread" src="https://github.com/user-attachments/assets/5bbfb670-7c4a-4e6b-b659-1621e1c64194"/>

<img width="640" alt="Screenshot From 2025-07-10 18-59-17" src="https://github.com/user-attachments/assets/82e18b6e-c901-4570-83e0-b0dfe88f5e18" />

> Note that plot that has never been claimed by anybody before will not be tracked.

- Created plot will be tracked on discord at the *configured* forum
- Plot histories can be seen at the first message of each plot forum
- In the forum, user can claim or abandon the plot. Reclaiming abandoned plot is also possible
- Claimed plot will have an embed display sent to the thread chat with interaction buttons to help claim owner with their plot
- Quick tips for the plot's owner can be seen by clicking the help button



## Tracked Information

Tracked status are hard-coded and are handled specifically by their use cases.

| ⚪ On Going | 🟡 Finished | 🟢 Approved | 🔴 Rejected | 🟣 Abandoned | 🔵 Archived |
| ----------- | ----------- | ----------- | ----------- | ------------ | ----------- |

## Review Process

<img height="124" alt="Rejected Plot" src="https://github.com/user-attachments/assets/cb671b6b-1f87-482b-b630-ca4197514cf1" />

<img height="124" alt="Reviewed Plot" src="https://github.com/user-attachments/assets/35602711-e21d-47a5-9429-3357f9ce1260" />


Review can be seen privately with the feedback button.


<img width="428" alt="Rejected Plot with review" src="https://github.com/user-attachments/assets/82738ee6-263a-4d16-8ae8-60047168072f" />


### ✅ Approving Plot

<aside>
⚠️ <strong>1 - 4 Screenshots is required to approve and archive a plot</strong>
</aside>

1. Approve the plot with in-game review book
2. Send approved message for the plot
3. Notification will be sent to notify owner of the approval reason
    
    > `Approved Notification`
    > 
    > 
    > ![image.png](Plot-System%20Manual%201f796702bc8d801c8446e76364f6d03e/image%201.png)
    > 
4. **Archiving Plot**
    
    <aside>
    🔵 **Approved plot must be archived and showcase to** **`#completed-plots` forum**
    
    run the command **`/review archive <ID> <True>`** To archive the given plot ID and edit the plot status as archived
    
    - Interactive response will be sent to ask for an image attachment
        
        ![image.png](Plot-System%20Manual%201f796702bc8d801c8446e76364f6d03e/image%202.png)
        
    - After successfully archived the plot, a showcase option will pop up
        
        ![image.png](Plot-System%20Manual%201f796702bc8d801c8446e76364f6d03e/image%203.png)
        
    - Press **`Showcase Now`**  And the archive process is **completed**!
        
        ![image.png](Plot-System%20Manual%201f796702bc8d801c8446e76364f6d03e/image%204.png)
        
    </aside>
    

---

### 🟥 Rejecting Plot

1. Reject the plot with in-game review book
2. Send rejected reason for the plot
3. Notification will be sent to notify owner of the rejected reason
    
    > `Rejected Notification`
    > 
    > 
    > ![image.png](Plot-System%20Manual%201f796702bc8d801c8446e76364f6d03e/image%205.png)
    > 

---

### Manual Control

🔵 **`/`plotctl archive** **`id`** **`override`**

Attach images to plot and mark as archived 


🔵 **`/`plotctl fetch** **`id`** **`override` `status?`**

Manually fetch/update plot to a new status


🟡 **`/`plotctl showcase** **`id`**

Showcase a plot ID required the plot to be archived first


🔴 **`/`plotctl delete** **`id`**

Delete a plot ID from being tracked by the system


---


