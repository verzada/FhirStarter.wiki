# Folder structure
The [FhirStarter.Inferno](https://github.com/verzada/FhirStarter/tree/master/src/FHIRStarter.Inferno) contains references to FhirStarter.Bonfire and Fhirstarter.Flare project.

The ExamplePatientService under Services is meant to get you going.

To create your own service, make a new service under Services like this
`public class ExampleService : IFhirService 
  {
  }`


Let Visual Studio add the missing methods so you end up with something like this

` public class ExampleService : IFhirService
    {
        public List<string> GetSupportedResources()
        {
            throw new NotImplementedException();
        }

        public string GetAlias()
        {
            throw new NotImplementedException();
        }

        public List<ModelInfo.SearchParamDefinition> SearchParameters()
        {
            throw new NotImplementedException();
        }

        public OperationDefinition GetOperationDefinition()
        {
            throw new NotImplementedException();
        }

        public HttpResponseMessage Create(IKey key, Resource resource)
        {
            throw new NotImplementedException();
        }

        public Base Read(SearchParams searchParams)
        {
            throw new NotImplementedException();
        }

        public Base Read(string id)
        {
            throw new NotImplementedException();
        }

        public HttpResponseMessage Update(IKey key, Resource resource)
        {
            throw new NotImplementedException();
        }

        public HttpResponseMessage Delete(IKey key)
        {
            throw new NotImplementedException();
        }
    }`