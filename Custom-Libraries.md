Custom libraries for cbb can be made with C# code. Cbb dynamically loads the valid CLI .dll's by searching for classes that implement the [ILoadable interface](https://github.com/GitHababi/C-Double-Flat/blob/main/C-Double-Flat/Core/Utilities/ILoadable.cs). Make sure to import the `C_Double_Flat.Core.Utilities` namespace into your project to find this class. If your Cbb library has other dependencies, ensure to keep the dlls for the dependencies with the library dll. Do not publish your project, instead locate the bin folder for your project and use the dll found in there. Publishing yields a nuget package, which the interpreter has no clue how to deal with.

If you wish to have libraries load by default, place the dlls in the `lib/` folder within your Cbb installation directory.

