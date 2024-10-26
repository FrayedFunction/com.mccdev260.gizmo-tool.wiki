# Line
<img width="1278" alt="Screenshot 2024-10-15 022406" src="https://github.com/user-attachments/assets/75c474b7-6259-47c6-b8a9-0f1da9abc3e3">

## Description
Draws a line from `Origin Transform` to a target position.

## Serialized Properties
| Type | `Property` | Result  |
| ---- | -------- | ------- |
| Transform | `Target Transform` | The referenced transform controls the end point of the line. |
| Vector3 | `Target Position`  | _Only visible if `Target Transform` is **null**._ <br> Directly Set the end point of the line as a world position. |

## Unity Docs
[Unity - Scripting API: Gizmos.DrawLine](https://docs.unity3d.com/ScriptReference/Gizmos.DrawLine.html)

# Line List
<img width="1277" alt="Screenshot 2024-10-15 022851" src="https://github.com/user-attachments/assets/32068084-92c4-472b-a751-627d4bed4d0c">

## Description
Draws multiple lines between pairs of points. More efficient than multiple Line gizmos.

## Serialised properties
| Type | `Property` | Result  |
| ---- | -------- | ------- |
| bool | `Use Transform Array` | Use transforms instead of directly setting each point as a world position. |
| Vector3[] | `Points` | _Visible if `UseTransformArray` is **false**._ <br> Array of Vector3 point pairs for lines to be drawn between. |
| Transform[] | `Transform Points` | _Visible if `Use Transform Array` is **true**._ <br> Array of Transform point pairs for lines to be drawn between. |

## Unity Docs
[Unity - Scripting API: Gizmos.DrawLineList](https://docs.unity3d.com/ScriptReference/Gizmos.DrawLineList.html)


# Line Strip
<img width="1279" alt="Screenshot 2024-10-15 022919" src="https://github.com/user-attachments/assets/01536c9c-d402-4968-86be-6e8acd221784">

## Description
Draw a line between each point in the list.

## Serialised properties
| Type | `Property` | Result  |
| ---- | -------- | ------- |
| bool | `Use Transform Array` | Use transforms instead of directly setting each point as a world position. |
| bool | `Looped` | Should the last point in the array draw a line back to the first point. |
| Vector3[] | `Points` | _Visible if `UseTransformArray` is **false**._ <br> Array of Vector3 point pairs. |
| Transform[] | `Transform Points` | _Visible if `Use Transform Array` is **true**._ <br> Array of Transform point pairs.|

## Unity Docs
[Unity - Scripting API: Gizmos.DrawLineStrip](https://docs.unity3d.com/ScriptReference/Gizmos.DrawLineStrip.html)
