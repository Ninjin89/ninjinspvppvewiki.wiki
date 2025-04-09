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
