Create GUI with Elements
========================
Initially, begin by crafting a new class that extends from the `Gui` class. Following this, you'll choose a new data structure, in this case, Is called `LabelData`, and configure its properties as desired.

Once this setup is complete, you can proceed to create a new Element, for instance, a `LabelElement`, and seamlessly integrate it into the `Gui` using the `AddElement` method.

```cs
public class MyGui : Gui {
    
    public MyGui(string name) : base(name) { }

    protected override void Init() {
        base.Init();
        
        LabelData labelData = new LabelData() {
            Font = FontHelper.GetDefault(),
            FontSize = 50,
            Spacing = 4,
            Text = "Sparkle Engine!",
            Color = Color.WHITE,
            HoverColor = Color.GRAY,
            Rotation = 0
        };
        
        this.AddElement(new LabelElement("name", labelData, Anchor.Center, Vector2.Zero));

        // ADD MORE ELEMENTS HERE:
    }
}
```