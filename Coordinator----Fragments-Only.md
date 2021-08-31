# Intro
Flow A in this sample takes the approach of a `Single Activity Application`. So, we just add our fragments to the root `main_navigation.xml` file. Below will walk through the implementation.

This does not use the destination implementation of the android navigation component, as our Coordinator implementation basically does that for us with a lot more customization and control.

# Navigation graph file
Here we just define our fragments in Flow A in the navigation file
```
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/mobile_navigation"
    app:startDestination="@id/rootFragment">

    <fragment
        android:id="@+id/rootFragment"
        android:name="com.heathercronin.sample.coordinatorapp.view.RootFragment"
        android:label="RootFragment"/>

    <fragment
        android:id="@+id/flowAFragmentOne"
        android:name="com.heathercronin.sample.coordinatorapp.view.flowa.FlowAFragmentOne"
        android:label="FlowAFragmentOne"/>

    <fragment
        android:id="@+id/flowAFragmentTwo"
        android:name="com.heathercronin.sample.coordinatorapp.view.flowa.FlowAFragmentTwo"
        android:label="FlowAFragmentTwo"/>
</navigation>
```

# Activity setup
Setup the layout for the activity to reference the navigation graph file in the `NavHostFragment`
```
<?xml version="1.0" encoding="utf-8"?>
<layout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical">

        <fragment
            android:id="@+id/nav_host_fragment"
            android:name="androidx.navigation.fragment.NavHostFragment"
            android:layout_width="match_parent"
            android:layout_height="0dp"
            app:defaultNavHost="true"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:navGraph="@navigation/main_navigation" />

    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```

# Configuration in the Activity
When launching the activity, we need to get a reference to the `NavController` and pass this to the `Navigator` so that it can execute the navigation requests. This is a lazy-initialization, as we cannot inject this dependency at build time.

`MainActivity.kt`
```
override fun onCreate(savedInstanceState: Bundle?) {
    AndroidInjection.inject(this)
    super.onCreate(savedInstanceState)
    setContentView(binding.root)

    navController = findNavController(R.id.nav_host_fragment)
    rootCoordinator.updateNavControllerOnViewCreated(navController)
}
```
_Note: when the activity is destroyed, we should also be calling clearNavigationController_