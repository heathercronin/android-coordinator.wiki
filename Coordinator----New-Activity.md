# Intro
This is in large part the same this as the [Coordinator -- Fragments only](https://github.com/heathercronin/android-coordinator/wiki/Coordinator----Fragments-Only) approach. However, I really like this approach for launching new flows, because it creates a much more modular approach. This is the same implementation as the "Fragments" only approach, however we create a new activity, navigation graph, and dagger modules

This is what we use in "Flow B" in this sample application, so refer to the implementation there for more details.

# Dagger Modules
While not necessary, it creates a lot more organization in our dagger implementation. We just add our modules from our new flow as a dependency to the parent module. See the `FragmentBindings` dagger module as an example:
```
@Module(includes = [
    FlowBFragmentBindings::class
])
abstract class FragmentBindings {
    @ContributesAndroidInjector
    abstract fun contributesRootFragment(): RootFragment

    @ContributesAndroidInjector
    abstract fun contributesFlowAFragmentOne(): FlowAFragmentOne

    @ContributesAndroidInjector
    abstract fun contributesFlowAFragmentTwo(): FlowAFragmentTwo
}
```

# Navigation graph
We create a new navigation graph for our new activity:
```
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/mobile_navigation"
    app:startDestination="@id/flowBFragmentOne">

    <fragment
        android:id="@+id/flowBFragmentOne"
        android:name="com.heathercronin.sample.coordinatorapp.view.flowb.FlowBFragmentOne"
        android:label="FlowBFragmentOne"/>

    <fragment
        android:id="@+id/flowBFragmentTwo"
        android:name="com.heathercronin.sample.coordinatorapp.view.flowb.FlowBFragmentTwo"
        android:label="FlowBFragmentTwo"/>
</navigation>
```

We set this up the same way as highlighted in the "Fragments Only" approach and pass this new `NavController` to our coordinator. The basic idea here is when we launch a new activity, we want to update the `navController` instance in our `Navigator` to the new one specified in our new Activity. However, when we navigate back to the root, we want the previous `navController` to resume.
