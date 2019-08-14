ReorderableListDrawer
---

[[https://github.com/chaolunner/UnityFramework/wiki/images/reoderable-list-structure.png]]

- **Usage**

  To draw an array as a ReorderableList, mark the property with the Reorderable attribute
  ```
  // Add this `using` statement to the top of your file
  using UniEasy;

  public class ReordrableListTest : MonoBehaviour
  {
      [Reorderable]
      public string[] stringArray; // This will be drawn with a ReorderableList

      public List<string> stringList; // This will be drawn as a default array
  }
  ```

- **Inline `ScriptableObject` editing**

  Edit settings stored in a ScriptableObject in the inspector with the Reorderable attribute

  ```
  public class SkinData : ScriptableObject
  {
      public string Id;
      public Sprite Sprite;
  }

  public class TestEntity : MonoBehaviour
  {
      public string EntityName;

      // Add the Reorderable attribute to edit the ScriptableObject in the GameObject inspector
      // When the Skin is empty, a Create button will be displayed on the right of the inspector on the right side of the Skin column
      // When the Skin is not empty, a Foldout button will be displayed, and you can quickly check the internal data of SkinData through it.
      [Reorderable]
      public SkinData Skin;
  }
  ```

- **Custom Inspectors**

  Custom inspectors will not automatically draw arrays as ReorderableLists unless they inherit from ReorderableDrawer

  ```
  [CustomEditor(typeof(YourCustomClass))]
  public class CustomReorderableInspector : ReorderableDrawer
  {
      // Called by OnEnable
      protected override void Initialize()
      {
          base.Initialize();
      }

      // Override this function to draw
      protected override void DrawInspector()
      {
          // Draw all properties
          // Change DrawPropertiesAll function or Add new functions here
          /*
          DrawPropertiesAll();
          */

          // Write your custom inspector functions here
          EditorGUILayout.HelpBox("This is a custom inspector", MessageType.Info);
      }
  }
  ```

  You can also refer to `EntityBehaviourDrawer`, `FeatureDrawer`

- **Draw Object Reference Property Field in List**

  ```
  // Add this `using` statement to the top of your file
  using UniEasy;

  public class ReordrableComponent : MonoBehaviour
  {
      public float FloatValue;
      public string StringValue;
  }

  public class ReordrableListTest : MonoBehaviour
  {
      // Important is add isDrawObjectReference = true
      [Reorderable (isDrawObjectReference: true)]
      public ReordrableComponent[] List1;
      [Reorderable (isDrawObjectReference: true)]
      public ScriptableObject[] List2;
  }
  ```

- **DropdownMenuAttribute**

  Use `DropdownMenuAttribute` can quickly override the dropdown menu function of reorderable list

  DropdownMenuAttribute(typeof(`T`)), `T` is the parent class of the class you want to add

  Also can be referred to `EntityBehaviour`, `Feature`, `StateMachineHandler`, `PublishEvent`

  ```
  public class ReordrableListTest : MonoBehaviour
  {
      [Reorderable, DropdownMenuAttribute(typeof(RuntimeComponent))]
      public ReordrableComponent[] List1;
  }
  ```

- **BackgroundColorAttribute**

  Use `BackgroundColorAttribute` can add a custom background to your reorderable list, making it easier for you to distinguish your list

  Also can be referred to `EntityBehaviour`, `Feature`, `StateMachineHandler`, `SceneInstaller`, `Context`

  ```
  public class ReordrableListTest : MonoBehaviour
  {
      [Reorderable, BackgroundColor("#00808080")]
      public ReordrableComponent[] List1;
  }
  ```

ReorderableDrawer
---

`ReorderableDrawer` Inherit from `PropertyDrawer`, can draw array or list property(SerializedProperty) who has ReorderableAttribute

We can't use `EditorGUI.PropertyField()` directly, because Unity don't want `PropertyDrawer` deal the array or list

So I use `EasyGUI.PropertyField()` bypassing the restrictions of unity, maybe this is not a wise decision, but why not try it :P

ReorderableInspectableDrawer
---

Unity provided ReorederableList only support SerializedProperty, so I created `InspectableReorderableList` to support editing `InspectableProperty`

`ReorderableInspectableDrawer` Inherit from `InspectableDrawer`, can draw array or list property(InspectableProperty) who has ReorderableAttribute. See Also: <a href="#inspectabledrawer">InspectableDrawer</a> class

```
[InspectablePropertyDrawer (typeof(ReorderableAttribute))]
public class ReorderableInspectableDrawer : InspectableDrawer
{
    // Draw the property inside the given rect
    public override void OnGUI(Rect position, InspectableProperty property, GUIContent label)
    {
        // Draw the InspectableReorderableList, Please check the code for the details
        ...
    }
}
```

```
public class ViewComponent : RuntimeComponent
{
    [Reorderable]
    public List<Transform> Transforms;
}
```

InspectableDrawer
---

Is same as `PropertyDrawer`, The only difference is that it acts on the object of the `InspectableProperty` type and `PropertyDrawer` acts on the object of the `SerializedProperty` type

So If you want to the InspectableProperty, it has the same effect as SerializedProperty does, you need to use InspectableDrawer rewrite the class that inherits from the PropertyDrawer

Also can be referred to <a href="#reorderableinspectabledrawer">ReorderableInspectableDrawer</a>, `InspectorDisplayDrawer`, `MinMaxRangeDrawer`, `RangeDrawer`

EasyGUI(SerializedProperty)
---

EasyGUI is a partial class for drawing properties(SerializedProperty).

EasyGUI(InspectableProperty)
---

EasyGUI is a partial class for drawing properties(InspectableProperty). See Also: <a href="#inspectableobject">InspectableObject</a> class, <a href="#inspectableproperty">InspectableProperty</a> class

InspectableObject
---

InspectableObject and InspectableProperty are classes for editing properties on objects(System.Object) in a completely generic way that automatically handles undo and styling UI for prefabs

InspectableObject is used in conjunction with InspectableProperty and Editor classes

It exists only to make up for the problem that `SerializedObject` only can editing properties on UnityEngine.Object objects

See Also: <a href="#inspectableproperty">InspectableProperty</a> class

InspectableProperty
---

InspectableProperty and InspectableObject are classes for editing properties on objects(System.Object) in a completely generic way that automatically handles undo and styling UI for prefabs

InspectableProperty is used in conjunction with InspectableObject and Editor classes. See Also: <a href="#inspectableobject">InspectableObject</a> class

It exists only to make up for the problem that `SerializedProperty` only can editing properties on UnityEngine.Object objects
