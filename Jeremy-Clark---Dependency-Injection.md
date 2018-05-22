# Presentation by Jeremy Clark  -  DI Why? Getting a Grip on Dependency Injection
The presentation provides the overview about the technique which helps to provide loosely coupled code.
## Terms to Explain
### Inversion Control
In traditional programming the custom code, that express the purpose of the task, calls the library function to take care about the generic tasks. The inversion control technique use compared to the traditional programming injection of the custom code to the generic framework to be called by it.

### Dependency Injection
The dependency injection is the a set of the software design principles that enable us to develop loosely coupled code.
An injection is the process of passing object to the dependent object (client). The passing the object to the dependent object, instead of instantiate it there, is a fundamental principle of the dependency injection.
StackOverflow says: "Dependency injection is a 25 dollar term for 5 cent concept"

## MVVM Application Layers
The application is split to layers which encapsulate the following tasks:
1. **View** (Presentation Layer/UI) - The layer represents presentation of data to the customer. For the C# the layer is written in XAML together with the partial class which (code is joined with markup when the code is markup-compiled)
2. **ViewModel** - holds the state of the application, implements the INotifyPropertyChanged and INotifyCollectionChanged.
3. **Model** (Bussines Logic/ Data)

## Tight Coupling Implementation
The object is instantiated directly in the class
### Model View
        public MainWindowViewModel()
        {
            Repository = new ServiceRepository();
        }
### Service Repository
        public ServiceRepository()
        {
            ServiceProxy = new PersonServiceClient();
        }

## Tight Coupling Implementation
The object is instantiated directly in the class
### View
        public MainWindow()
        {
            InitializeComponent();
            ViewModel = new MainWindowViewModel();
            DataContext = ViewModel;
        }
### Model View
        public MainWindowViewModel()
        {
            Repository = new ServiceRepository();
        }
### Service Repository
        public ServiceRepository()
        {
            ServiceProxy = new PersonServiceClient();
        }

## Loose Coupling Implementation
The object is instantiated directly in the class
By Testing need to mock the important implementation of the f.i. get data
### View
        public MainWindow()
        {
            InitializeComponent();
            ViewModel = new MainWindowViewModel();
            DataContext = ViewModel;
        }
### Model View
**DI inject to constructor -> adapter+connection**
        public MainWindowViewModel(IPersonRepository repository)
        {
            Repository = repository;
        }
### Service Repository
**DI setProperty -> testing, the default implementation is used id non provided
        private IPersonService serviceProxy;
        public IPersonService ServiceProxy
        {
            get
            {
                if (serviceProxy == null)
                    serviceProxy = new PersonServiceClient();
                return serviceProxy;
            }
            set { serviceProxy = value; }
        }
cached decorator:
        public CachingRepository(IPersonRepository wrappedPersonRepository)
        {
            _wrappedRepository = wrappedPersonRepository;
        }
        public Person GetPerson(int id)
        {
            ValidateCache();
            return _cachedItems.FirstOrDefault(p => p.Id == id);
        }
**DI Interface Injection**
* REFLECTION
* NINJECT, 
* UNITY, 
* LATE_BINDING !!!!!!!!!!!!!!!!!!!!! EXE + DLL + CONFIGURATION
* BOOTSTRAPER

## Advantages
* 1. Extensibility
* 1. Late Binding
* 1. Parallel Development
* 1. Maintainability
* 1. Testability

• Adherence to S.O.L.I.D. Design Principles.

