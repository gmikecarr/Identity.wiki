# Functional description
Identity.jar is a simple command line application taking the path to the directory to be scanned as its' one and only argument. It recursively traverses the directory tree searching for files named 'Identity.yml' which it will deserialise into objects of class Instance, the instantiated objects are stored in an List. At the same time as Identities are instantiated the license name is added to a HashSet (Since Hashset guarantees unique entries).

After successful completion of the directory traversal the list of Identities is printed to console as an unordered list followed by an unordered list of unique license names.

Identities are stored in a list to allow package dependencies to be portrayed as a tree in later versions.

## Class Identity
A simple class with public properties for each attribute. No need for anything more complex for this requirement.

        public class Identity {
            public String PackageName;
            public String OriginUrl;
            public String License;
            public String Copyright;
            public String Licensor;
            public ArrayList<String> Dependencies;
        }
## Identity.yml
The yaml files may contain multiple Yaml documents since there may be more than one package in a given directory. See the example below.

        PackageName: Package Name string
        OriginUrl: 'Origin URL'
        License: License name string
        Copyright: 'Copyright string'
        Licensor: 'Licensor name string'
        Dependencies:
            - Dependency package name strings
            - as a list
        ---
        #Next Identity document
        PackageName: Package Name string
        OriginUrl: 'Origin URL'
        License: License name string
        Copyright: 'Copyright string'
        Licensor: 'Licensor name string'
        Dependencies: #Dependency list may be empty
