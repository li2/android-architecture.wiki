![](https://cdn-images-1.medium.com/max/2000/1*KqjANMe67JfzRNp0-QQIEw.png)
> image from [Mert Şimşek: New Android Injector with Dagger 2 — part 2](https://medium.com/@iammert/new-android-injector-with-dagger-2-part-2-4af05fd783d0)

## Injecting Activity objects | [commit](https://github.com/li2/android-architecture/commit/d50d2532dd8c2f005dbcd92b4f753b5a4f37fee0)

```diff

-public class DemoApplication extends Application {
+public class DemoApplication extends DaggerApplication {
+
+    @Override
+    protected AndroidInjector<? extends DaggerApplication> applicationInjector() {
+        AppComponent appComponent = DaggerAppComponent.builder().application(this).build();
+        appComponent.inject(this);
+        return appComponent;
+    }


+/**
+ * Android apps have one application class. That is why we have one application component.
+ * This component is responsible for providing application scope instances (eg. OkHttp, Database, SharedPrefs.).
+ * This Component is root of our dagger graph. Application component is providing 3 module in our app:
+ *
+ *     - {@link AndroidInjectionModule} We didn't create this. It is an internal class in Dagger 2.10.
+ *           Provides our activities and fragments with given module,
+ *           to ensure that all bindings necessary for these base types are available.
+ *
+ *     - {@link ActivityBuilder} We created this module and map all our activities here.
+ *
+ *     - {@link AppModule} We created this module to provide retrofit, persistence db, shared pref etc here.
+ */
+@Singleton
+@Component(modules = {
+        AndroidSupportInjectionModule.class,
+        AppModule.class,
+        ActivityBuilder.class,
+})
+public interface AppComponent extends AndroidInjector<DaggerApplication> {
+
+    void inject(DemoApplication app);
+
+    @Override
+    void inject(DaggerApplication instance);
+
+    @Component.Builder
+    interface Builder {
+        @BindsInstance
+        Builder application(Application application);
+        AppComponent build();
+    }
+}


+/**
+ * We provide retrofit, OKHttp, persistence db, shared pref etc here.
+ * There is an important detail here. We have to add our sub-components to AppModule.
+ * So our dagger graph will understand that.
+ */
+@Module
+public class AppModule {
+    @Provides
+    @Singleton
+    Context provideContext(Application application) {
+        return application;
+    }
+}


+/**
+ * This is a given module to dagger.
+ * We map ALL our activities here, then Dagger knows our activities in compile time.
+ */
+@Module
+public abstract class ActivityBuilder {
+
+    @ContributesAndroidInjector(modules = ArticleDetailActivityModule.class)
+    abstract ArticleDetailActivity bindArticleDetailActivity();
+}


+/**
+ * This module provides the activity related instances.
+ */
+@Module
+public class ArticleDetailActivityModule {
+
+    @Provides
+    ArticleDetailViewModel provideArticleDetailViewModel(ArticleDetailActivity activity, ArticleDetailViewModelFactory factory) {
+        return ViewModelProviders.of(activity, factory).get(ArticleDetailViewModel.class);
+    }
+}


-public class ArticleDetailActivity extends AppCompatActivity {
+public class ArticleDetailActivity extends DaggerAppCompatActivity {
-    private ArticleDetailViewModel mViewModel;
+    // error: Dagger does not support injection into private fields
+    @Inject
+    ArticleDetailViewModel mViewModel;
 
-        ArticleDetailViewModelFactory factory = InjectorUtils.provideArticleDetailViewModelFactory(this);
-        mViewModel = ViewModelProviders.of(this, factory).get(ArticleDetailViewModel.class);
         mViewModel.getArticle(mArticleId).observe(this, article -> {
```

## Injecting Fragment objects | [commit](https://github.com/li2/android-architecture/commit/debea7d605bde63b8bcf40e9a2d3aa149d23d652)

1. its host Activity extends `DaggerAppCompatActivity`;
2. it extends `DaggerFragment`;
3. Use `@Inject` to annotate fields of this fragment that **REQUIRE** dependency, then delete relates code that create the fields instance;
4. Use `@Inject` to annotate constructors that **PROVIDE** dependency, or
5. Create a `@Module` annotated class, and within this class use an `@Provides` annotated method to provide a dependency.
6. Use `ContributesAndroidInjector` to install module to dagger graph, because the fragment must be hosted by one activity, that means the activity should also be added to dagger graph:
    > This annotation must be applied to an abstract method in a {@link dagger.Module} that returns a concrete Android framework type (e.g. Activity, Fragment, Service, etc). The method should have no parameters.
    
    ```java
    /**
     * ArticleListFragment is hosted by ArticleListActivity, so we need to
     * install the fragment's module to this activity.
     */
    @ContributesAndroidInjector(modules = { ArticleListActivityHostedFragment.class })
    abstract ArticleListActivity bindArticleListActivity();

    /**
     * The reason to create this class is that this activity maybe host many fragments.
     */
    @Module
    abstract class ArticleListActivityHostedFragment {

        @ContributesAndroidInjector(modules = ArticleListFragmentModule.class)
        abstract ArticleListFragment bindArticleListFragment();

        // another fragment ...
    }
    ```


## @Inject doesn’t work everywhere to provide dependency

- Interfaces can’t be constructed.
- Third-party classes can’t be annotated.
- Configurable objects must be configured!


## Add @Inject to constructor to provide dependency, instead of defining an unnecessary @Provides annotation | [commit](https://github.com/li2/android-architecture/commit/e721b1a398f2e48b4147a9f289327585470ecf8c)

Because `@Inject`-annotated constructor works here !

```diff
@Module 
public class ArticleListFragmentModule {
     ArticleListFragmentViewModel provideArticleListFragmentViewModel(ArticleListFragment fragment, ArticleListViewModelFactory factory) {
         return ViewModelProviders.of(fragment, factory).get(ArticleListFragmentViewModel.class);
     }
-    @Provides
-    ArticleListViewModelFactory provideArticleListViewModelFactory(Context context, DemoRepository repository) {
-        return new ArticleListViewModelFactory(repository);
-    }
 }

 public class ArticleListViewModelFactory extends ViewModelProvider.NewInstanceFactory {
     private final DemoRepository mRepository;
+    @Inject
     public ArticleListViewModelFactory(DemoRepository repository) {
         mRepository = repository;
     }
```


## Remove the parameters of constructor which the fields can be injected | [commit](https://github.com/li2/android-architecture/commit/972dac1e2b96518afc66fae5329414fc1c69216a) | [commit](https://github.com/li2/android-architecture/commit/4640244054ca9365758abfa42fa17a63b6a14635)

**simplify**

```diff
 public class ArticleListViewModelFactory extends ViewModelProvider.NewInstanceFactory {
-    private final DemoRepository mRepository;
+    @Inject
+    DemoRepository mRepository;
 
     @Inject
-    public ArticleListViewModelFactory(DemoRepository repository) {
-        mRepository = repository;
+    public ArticleListViewModelFactory() {
     }
```

This is another good code snippet to show the advantage of dagger. With dagger, we can simplify the constructor to a default one without any parameters. The fields which need to be initialized in constructor, just `@Inject` it. If we need to provide a singleton instance, just `@Singleton` it, **instead of using a `static` filed to hold the instance.**

> One of three types of dependency injection, [WIKI- Constructor injection](https://en.wikipedia.org/wiki/Dependency_injection#Constructor_injection): This method requires the client to provide a parameter in a constructor for the dependency.
>
> A class contains constructors that are invoked to create objects from the class blueprint. [Java Doc - Providing Constructors for Your Classes](https://docs.oracle.com/javase/tutorial/java/javaOO/constructors.html)

```diff
@Singleton
public class DemoRepository { 
-    private static final Object LOCK = new Object();
-    private static DemoRepository sInstance;
-    private final ArticleDao mArticleDao;
-    private final DemoWebService mDemoWebService;
-    private final AppExecutors mExecutors;
-    private final Context mContext;
+    @Inject
+    ArticleDao mArticleDao;
+    @Inject
+    DemoWebService mDemoWebService;
+    @Inject
+    AppExecutors mExecutors;
+    @Inject
+    Context mContext;
+
     private RateLimiter<String> repoListRateLimit = new RateLimiter<>(2, TimeUnit.MINUTES);

-    public DemoRepository(
-            Context context, ArticleDao articleDao, DemoWebService demoWebService, AppExecutors executors) {
-        mContext = context;
-        mArticleDao = articleDao;
-        mDemoWebService = demoWebService;
-        mExecutors = executors;
-    }
-
-    public synchronized static DemoRepository getInstance(
-            Context context, ArticleDao articleDao, DemoWebService demoWebService, AppExecutors executors) {
-        Log.d(LOG_TAG, "Getting the repository");
-        if (sInstance == null) {
-            synchronized (LOCK) {
-                if (sInstance == null) {
-                    sInstance = new DemoRepository(context, articleDao, demoWebService, executors);
-                    Log.d(LOG_TAG, "Made new repository");
-                }
-            }
-        }
-        return sInstance;
+    @Inject
+    public DemoRepository(){
     }
```

## Provide dependency for Configurable objects must be configured! | [commit](https://github.com/li2/android-architecture/commit/5ca31cc63b8561fd67d46664a0fe5a749cdacdc8)

But sometimes the object need to be configured, for example, it needs exactly integer instead of another instance:

```diff
public class DemoRepository {
-    private RateLimiter<String> repoListRateLimit = new RateLimiter<>(2, TimeUnit.MINUTES);
+    @Inject
+    RateLimiter<String> repoListRateLimit;
}

public class AppModule {
+    @Provides
+    RateLimiter<String> provideRateLimiter() {
+        return new RateLimiter<>(2, TimeUnit.MINUTES);
+    }
}
```

## Consider Dependency Inject whenever you want to use keyword `new` | [commit](https://github.com/li2/android-architecture/commit/e510c7f413c1483c93ef6b0aec6c7259e68bd1a6)

> cannot be provided without an @Inject constructor or from an @Provides-annotated method.

## Refer

- [Official Dagger User's Guide](https://google.github.io/dagger/users-guide)

- [New Android Injector with Dagger 2 — part 1](https://medium.com/@iammert/new-android-injector-with-dagger-2-part-1-8baa60152abe), [part 2](https://medium.com/@iammert/new-android-injector-with-dagger-2-part-2-4af05fd783d0), [part 3](https://android.jlelse.eu/new-android-injector-with-dagger-2-part-3-fe3924df6a89)
    > In part1, to attach activities/fragments to dagger graph, it create a lot boilerplate classes and needs a lot repetitive tasks, so is too complicated, so just walk through part1.
    > 
    > In part2, use `@ContributesAndroidInjector` **to simplify dagger graph**, [check this commit for details](https://github.com/iammert/dagger-android-injection/commit/5cf00f738751939b0d222e5da55e7f4384fa5798)
    > 
    > In part3, use `DaggerActivity`, `DaggerFragment`, `DaggerApplication` to reduce boilerplate in your Activity/Fragment/Application, use `AndroidInjector<T>` in your dagger components to reduce boilerplate too.

- [Github/codepath Wiki page: Dependency Injection with Dagger 2](https://github.com/codepath/android_guides/wiki/Dependency-Injection-with-Dagger-2)

- [JANISHAR ALI: Introduction to Dagger 2, Using Dependency Injection in Android: Part 2](https://blog.mindorks.com/introduction-to-dagger-2-using-dependency-injection-in-android-part-2-b55857911bcd)

- [Eugene Matsyuk: Dagger 2. Part I. Basic principles, graph dependencies, scopes.](https://android.jlelse.eu/dagger-2-part-i-basic-principles-graph-dependencies-scopes-3dfd032ccd82)

- [神兵利器Dagger2](https://zhuanlan.zhihu.com/p/24454466)