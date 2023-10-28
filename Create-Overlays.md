Create Overlay
==============

To create an overlay, you simply need to create a new class that extends from the Overlay class.

```cs
public class MyOverlay : Overlay {
    
    public MyOverlay(string name) : base(name) { }

    protected override void Init() {
        base.Init();
    }

    protected override void Update() {
        base.Update();
    }

    protected override void AfterUpdate() {
        base.AfterUpdate();
    }
    
    protected override void FixedUpdate() {
        base.FixedUpdate();
    }

    protected override void Draw() { }
}
```

Enable Overlay
==============
Create a new MyOverlay object (the class you've crafted) and activate it with ease.

```cs
public class MyGame : Game {
    
    public MyGame(GameSettings settings) : base(settings) { }

    protected override void Init() {
        base.Init();

        this.MyOverlay = new MyOverlay("name");
        this.MyOverlay.Enabled = true;
        OverlayManager.AddOverlay(this.MyOverlay);
    }
}
```