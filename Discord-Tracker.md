# Discord Tracker

📌 Tracker for all created plot ID

<img src="https://github.com/user-attachments/assets/5bbfb670-7c4a-4e6b-b659-1621e1c64194" width="420" title="Plot-System Tracker Thread" alt="Plot-System Tracker Thread"/>


> Note that plot that has never been claimed by anybody before will not be tracked.

- Created plot will be tracked on discord at the *configured* forum
- Plot histories can be seen at the first message of each plot forum
- In the forum, user can claim or abandon the plot. Reclaiming abandoned plot is also possible
- Claimed plot will have an embed display sent to the thread chat with interaction buttons to help claim owner with their plot



## Tracked Information

Tracked status are hard-coded and are handled specifically by their use cases.

| ⚪ On Going | 🟡 Finished | 🟢 Approved | 🔴 Rejected | 🟣 Abandoned | 🔵 Archived |
| ----------- | ----------- | ----------- | ----------- | ------------ | ----------- |

## Review Process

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


