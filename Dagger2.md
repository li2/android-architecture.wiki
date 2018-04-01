The following 3 articles introduce how to use Dagger2 in a real Android App Project.

In part1, to attach activities/fragments to dagger graph, it create a lot boilerplate classes and needs a lot repetitive tasks, so is too complicated, so just walk through part1.

In part2, use `@ContributesAndroidInjector` **to simplify dagger graph**, [check this commit for details](https://github.com/iammert/dagger-android-injection/commit/5cf00f738751939b0d222e5da55e7f4384fa5798)

In part3, use `DaggerActivity`, `DaggerFragment`, `DaggerApplication` to reduce boilerplate in your Activity/Fragment/Application, use `AndroidInjector<T>` in your dagger components to reduce boilerplate too.

> [New Android Injector with Dagger 2 — part 1](https://medium.com/@iammert/new-android-injector-with-dagger-2-part-1-8baa60152abe), [part 2](https://medium.com/@iammert/new-android-injector-with-dagger-2-part-2-4af05fd783d0), [part 3](https://android.jlelse.eu/new-android-injector-with-dagger-2-part-3-fe3924df6a89)

![](https://cdn-images-1.medium.com/max/2000/1*KqjANMe67JfzRNp0-QQIEw.png)
<script src="https://gist.github.com/li2/10eca156e554e533050d16735e320ac2.js"></script>

[patch](https://gist.github.com/li2/10eca156e554e533050d16735e320ac2)

[commit](https://github.com/li2/android-architecture/commit/d50d2532dd8c2f005dbcd92b4f753b5a4f37fee0)