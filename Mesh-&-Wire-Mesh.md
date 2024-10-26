<img width="1279" alt="Screenshot 2024-10-14 200516" src="https://github.com/user-attachments/assets/3cb9a929-3932-4aac-8097-5905d084cc0f">

# Description
Draw a solid or wireframe mesh.

# Serialized Properties
| Type | `Property` | Result  |
| ---- | -------- | ------- |
| Mesh | `Mesh` | _Only visible if `Use Mesh On Filter` is **false**._ <br> The mesh to be drawn as a gizmo. |
| bool | `Use Mesh On Filter` | _Only visible if game object has a `Mesh Filter` component._ <br> Toggle if the mesh should be taken from attached `Mesh Filter`. |
| bool | `Use Attached Transform Values` | If **true**, gizmo will be controlled by the transform values of its game object. |
| bool | `Use Origin Transform Values`   | _Only visible if `Use Attached Transform values` is **false** & `Origin Transform` is **not null**._ <br> If **true**, gizmo will be controlled by the referenced `Origin Transform` |
| Vector3 | `Mesh Rotation` | _Only visible if `Use Attached Transform Values` & `Use Origin Transform Values` is **false**._ <br> Directly applies a rotation to the gizmo. |
| Vector3 | `Scale` | _Only visible if `Use Attached Transform Values` & `Use Origin Transform Values` is **false**._ <br> Directly sets the size of the gizmo in world space. |

# Unity Docs
[Unity - Scripting API: Gizmos.DrawMesh](https://docs.unity3d.com/ScriptReference/Gizmos.DrawMesh.html)

[Unity - Scripting API: Gizmos.DrawWireMesh](https://docs.unity3d.com/ScriptReference/Gizmos.DrawWireMesh.html)