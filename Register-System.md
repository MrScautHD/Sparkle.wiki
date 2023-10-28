Register System
===============

The Register system empowers you to efficiently manage your resources. To get started, you'll create a new class that extends the 'Registry' class. Then, utilize the Register method to register your objects.
```cs
public class ShaderRegistry : Registry {

    public static Shader LightShader { get; private set; }
    
    protected internal override void Load() {
        base.Load();

        LightShader = this.Register("light", () => this.Content.Load<Shader>("shaders/lighting"));
    }
}
```