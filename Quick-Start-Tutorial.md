### Overview

The purpose of this tutorial is to introduce Nursia and its base functionality such as rendering, scenes and asset management.

### Steps

1. Create MonoGame/FNA project.
2. Download [Assets.zip](https://github.com/user-attachments/files/23122484/Assets.zip). Unzip it into the project folder.
3. Add following lines into .csproj so assets would be copied into the build output folder:
```xml
  <ItemGroup>
    <None Update="Assets\**\*.*">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
  </ItemGroup>  
```
4. Use following Game class:
```c#
using AssetManagementBase;
using FontStashSharp;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;
using Nursia.Cameras;
using Nursia.Lights;
using Nursia.Primitives;
using Nursia.Rendering;
using Nursia.Standard;
using Nursia.Utilities;
using System;
using System.IO;
using System.Reflection;

namespace Nursia.Samples.Primives
{
	public class TutorialGame : Game
	{
		private readonly GraphicsDeviceManager _graphics;
		private readonly ForwardRenderer _renderer = new ForwardRenderer();
		private Camera _camera;
		private SceneNode _root;
		private CameraInputController _controller;
		private SpriteFontBase _font;
		private SpriteBatch _spriteBatch;

		public static string ExecutingAssemblyDirectory
		{
			get
			{
				string codeBase = Assembly.GetExecutingAssembly().Location;
				UriBuilder uri = new UriBuilder(codeBase);
				string path = Uri.UnescapeDataString(uri.Path);
				return Path.GetDirectoryName(path);
			}
		}

		public TutorialGame()
		{
			_graphics = new GraphicsDeviceManager(this)
			{
				PreferredBackBufferWidth = 1200,
				PreferredBackBufferHeight = 800
			};

			Window.AllowUserResizing = true;
			IsMouseVisible = true;
		}

		protected override void LoadContent()
		{
			base.LoadContent();

			// Output asset manager log to console
			AMBConfiguration.Logger = Console.WriteLine;

			// Required to work with Nursia
			Nrs.Game = this;

			// Create the perspective camera at position (0, 5, 5) looking at (0, 0, 0)
			_camera = new PerspectiveCamera
			{
				View = Matrix.CreateLookAt(new Vector3(0, 5, 5), Vector3.Zero, Vector3.Up)
			};

			// Create the camera controller that will allow to move and rotate using keyboard and mouse
			_controller = new CameraInputController(_camera);

			// Root scene node
			_root = new SceneNode();

			// Direct light
			var directLight = new DirectLight
			{
				Rotation = new Vector3(320, 320, 0),
				ShadowIntensity = 0.6f,
				Color = Color.White
			};
			_root.Children.Add(directLight);

			// Create the asset manager
			var assetManager = AssetManager.CreateFileAssetManager(Path.Combine(ExecutingAssemblyDirectory, "Assets"));

			// Textured plane
			var plane = new Primitives.Plane
			{
				NormalDirection = DigitalRiseModel.Primitives.NormalDirection.UpY,
				Scale = new Vector3(200, 1, 200),
				UScale = 50.0f,
				VScale = 50.0f,
				Material = new DefaultMaterial
				{
					DiffuseColor = Color.White,
					DiffuseTexture = assetManager.LoadTexture2D(GraphicsDevice, "Textures/checker.dds"),
					CastsShadows = false
				}
			};
			_root.Children.Add(plane);

			// Add model
			var model = assetManager.LoadModelNode("Models/mixamo_base.glb");
			_root.Children.Add(model);

			// Add some more primitives
			var sphere = new Sphere
			{
				Material = new DefaultMaterial
				{
					DiffuseColor = Color.Yellow
				},
				Translation = new Vector3(0, 3, -3)
			};
			_root.Children.Add(sphere);

			var capsule = new Capsule
			{
				Material = new DefaultMaterial
				{
					DiffuseColor = Color.RoyalBlue
				},
				Translation = new Vector3(3, 3, 0)
			};
			_root.Children.Add(capsule);

			// Font
			var fontSystem = assetManager.LoadFontSystem("Fonts/NotoSans-Regular.ttf");
			_font = fontSystem.GetFont(24);

			// SpriteBatch
			_spriteBatch = new SpriteBatch(GraphicsDevice);
		}

		protected override void Update(GameTime gameTime)
		{
			base.Update(gameTime);

			_controller.Update();
		}

		protected override void Draw(GameTime gameTime)
		{
			base.Draw(gameTime);

			GraphicsDevice.Clear(Color.Black);

			_renderer.Render(_root, _camera);

			_spriteBatch.Begin();

			_spriteBatch.DrawString(_font, $"Effect Switches: {_renderer.Statistics.EffectsSwitches}", new Vector2(0, 0), Color.White);
			_spriteBatch.DrawString(_font, $"Draw Calls: {_renderer.Statistics.DrawCalls}", new Vector2(0, 24), Color.White);
			_spriteBatch.DrawString(_font, $"Vertices Drawn: {_renderer.Statistics.VerticesDrawn}", new Vector2(0, 48), Color.White);
			_spriteBatch.DrawString(_font, $"Primitives Drawn: {_renderer.Statistics.PrimitivesDrawn}", new Vector2(0, 72), Color.White);
			_spriteBatch.DrawString(_font, $"Passes: {_renderer.Statistics.Passes}", new Vector2(0, 96), Color.White);

			_spriteBatch.End();
		}
	}
}
```
5. Run the project:
<img width="1202" height="832" alt="image" src="https://github.com/user-attachments/assets/aefbb60d-a1ab-4ca5-ac5a-66fe5b66eddf" />

6. You could move around the scene using following controls: [[CameraInputController]]