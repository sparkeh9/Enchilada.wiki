Enchilada uses NSubstitute in its own test suite; because interfaces are used all the way down, it is simple to mock out and avoid using concrete implementations.

Take the following example:

```C#
   using System.IO;
   using System.Text;
   using System.Threading.Tasks;
   using Enchilada.Infrastructure.Interface;
   using Mocks;
   using NSubstitute;
   using Xunit;

   public class When_mocking_enchilada_for_use_in_an_external_system
   {
      [ Fact ]
      public async Task Should_provide_mockable_usage()
      {
         var file = Substitute.For<IFile>();
         file.Name.Returns( "test.jpg" );
         file.OpenReadAsync().Returns( new MemoryStream( Encoding.UTF8.GetBytes( "whatever" ) ) );

         var enchilada = Substitute.For<IEnchiladaFilesystemResolver>();
         enchilada.OpenFileReference( Arg.Any<string>() )
                  .Returns( file );

         var controllerForTest = new ExampleController( enchilada );
         await controllerForTest.Index( "a-bucket", "jibble.jpg" );

         enchilada.Received( 1 ).OpenFileReference( "enchilada://a-bucket/jibble.jpg" );
      }
   }
```

And now its usage in your own code

```C#
   using System.IO;
   using System.Threading.Tasks;
   using Enchilada.Infrastructure.Interface;

   public class ExampleController
   {
      private readonly IEnchiladaFilesystemResolver enchilada;

      public ExampleController( IEnchiladaFilesystemResolver enchilada )
      {
         this.enchilada = enchilada;
      }

      public async Task<string> Index( string bucket, string imageName )
      {
         using( var downloadFileReference = enchilada.OpenFileReference( $"enchilada://{bucket}/{imageName}" ) )
         {
            using( var downloadFileStream = await downloadFileReference.OpenReadAsync() )
            {
               long size = downloadFileReference.Size;

               var reader = new StreamReader( downloadFileStream );
               return await reader.ReadToEndAsync();
            }
         }
      }
   }
```