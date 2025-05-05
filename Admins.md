# Admin Configuration

This is the configuration for admin GUIDs used to grant administrator privileges within the system.

---

### Properties:

- **`AdminGUIDs`**  
  `Type: Array of Strings`  
  Contains the list of GUIDs (Globally Unique Identifiers) for administrators. Each GUID represents an admin and grants them administrator-level access to the system.

  **Example**:  
  ```json
  "AdminGUIDs": [
      "L8F4XK8K0cDa9gb_j4CCRTCB7vG_V-qwSjQDrRz=H88A"
  ]

Explanation:

    Each entry in the array is a unique string that identifies an admin.
    These GUIDs must be securely stored and managed to ensure proper access control to reload config files in-game.


# Finding the GUID of a Player:
---

### Community Online Tools:
![grafik](https://github.com/user-attachments/assets/e45f8bb8-76b5-461b-b57e-802896992aad)

### VPP:

![grafik](https://github.com/user-attachments/assets/361a0a9f-a386-402e-81e7-62ed3886cdd9)



IT HAS TO MATCH 100% and if you first time add yourself as admin make sure you restart the server or do it before server runs.
After the first admin was set, you can set next admins and "Reload Admins" with Admin-Menu, than the new Admin has to re-log once and wait 5-10seconds.

- Make sure you are not missing the equal "=" sign.

### Open the Admin Menu

---
![grafik](https://github.com/user-attachments/assets/9252d421-b37b-4bed-8fe6-36059c3984b8)

