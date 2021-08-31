# Intro
This repository provides a sample for 2 major pieces of architecture:
1. MVVM
2. Coordinator pattern

They are distinct pieces of the architecture yet related. The coordinator sits on top of the MVVM architecture and is integrated via the delegate pattern to the view and viewmodel.

# View Integration
The Coordinator is responsible for creating the viewModels. Why? This is so we can use a delegate pattern between the ViewModel and Coordinator to allow certain actions to take place. For example, when a user taps a button in a view, we want the viewmodel to notify the Coordinator to take some action; whether that's navigating to a new fragment, activity, or opening a dialog. The code snippet below shows how to get an instance of your `ViewModel` in your view via the coordinator:

```
class RootFragment: BaseFragment() {
    @Inject
    lateinit var coordinator: RootCoordinator

    private lateinit var viewModel: RootFragmentViewModel

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        viewModel = coordinator.createViewModel(
            this,
            viewModelFactory,
            viewLifecycleOwner,
            RootScreen.Index
        ) as RootFragmentViewModel
    }
}
```
_Note: BaseFragment is an implementation of Fragment that does some bsaic dagger setup._

# ViewModel Integration
As mentioned previously, our `ViewModel` instance will be created in the coordinator, so now we need to integrate these two so that the coordinator can navigate for us. We use a delegate pattern here. We are essentially connecting our ViewModel and Coordinator via an interface.

Steps to Implement this:
1. Create an interface that clearly defines the actions that can be taken on the applicable screen. For example, here is a delegate used on the `RootFragment`
```
interface RootScreenViewModelDelegate {
    fun topButtonClicked()
    fun bottomButtonClicked()
}
```
2. Implement the interface in the applicable Coordinator.
```
override fun topButtonClicked() {
    flowACoordinator.start(NoParams) {
        // Add anything here that you'd like executed when this child coordinator completes
    }
}

override fun bottomButtonClicked() {
    flowBCoordinator.start(NoParams)
}
```
_The coordinator can choose to implement this interface however it makes sense. In some scenarios, it may just be navigating to another screen in this flow, however in the example above it launches a new coordinator in each method._

3. When setting up your `ViewModel` create a public property for the delegate reference:
```
class RootFragmentViewModel @Inject constructor(
    val repository: RootRepository
): ViewModel() {
    var delegate: RootScreenViewModelDelegate? = null
    // More implementation below ....
}
```

4. When creating the `viewModel` in your coordinator, assign the delegate reference:
```
override fun createViewModel(
    viewModelStoreOwner: ViewModelStoreOwner,
    viewModelFactory: ViewModelProvider.Factory,
    lifecycleOwner: LifecycleOwner,
    screen: RootScreen
): ViewModel? {
    return when (screen) {
        is RootScreen.Index -> {
            ViewModelProvider(viewModelStoreOwner, viewModelFactory)
                .get(RootFragmentViewModel::class.java).apply {
                delegate = this@RootCoordinator
           }
        }
        else -> null
    }
}
```