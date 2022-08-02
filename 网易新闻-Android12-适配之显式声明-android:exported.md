# 网易新闻 Android12 适配之显式声明 android:exported

## Gradle:4.1.3 适配 - Gradle 脚本

android:exported 这个字段出现在 Android APP Project 的 AndroidManifest.xml 中，作用是：是否支持其它应用调用当前组件。

Android12 升级的官方申明是：
> Android四大组件 Activity，Service，Provider，Receiver 四大组件中都具有该属性：如果四大组件中有intent-filter节点，则需要指定android:exported为true或为false。

那么网易新闻及其他项目中我们自己代码中的 AndroidManifest.xml 可以自行调整，但是第三方库就存在没有显示声明的问题，需要通过在编译时统一修改。

网易新闻使用的 Gradle Tools Version 如下：

    dependencies {
        classpath "com.android.tools.build:gradle:4.1.3"
        ······
    }


在 App-Moudle 中的 build.gradle 文件中新增如下代码：

    /**
     * 显示声明 android:exported
     */
    android.applicationVariants.all { variant ->
        variant.outputs.all { output ->
            output.processResources.doFirst { pm ->
                String manifestPath = output.processResources.manifestFile
                // Manifest 文件
                def manifestFile = new File(manifestPath)
                def xml = new XmlParser(false, true).parse(manifestFile)
                def exportedTag = "android:exported"
                // 指定 space
                def androidSpace = new groovy.xml.Namespace('http://schemas.android.com/apk/res/android', 'android')
                //挑选要修改的节点，没有指定的 exported 的才需要增加
                def nodes = xml.application[0].'*'.findAll {
                    (it.name() == 'activity' || it.name() == 'receiver' || it.name() == 'service') && it.attribute(androidSpace.exported) == null
                }
                // 添加 exported，默认 false
                nodes.each {
                    def isMain = false
                    it.each {
                        if (it.name() == "intent-filter") {
                            isMain = true
                        }
                    }
                    it.attributes().put(exportedTag, "${isMain}")
                }
                // 重新 Manifest 文件
                PrintWriter pw = new PrintWriter(manifestFile)
                pw.write(groovy.xml.XmlUtil.serialize(xml))
                pw.close()
            }
        }
    }


后来因为项目依赖需要 Gradle Tools 升级，新版本如下：

    dependencies {
        classpath "com.android.tools.build:gradle:4.2.0"
        ······
    }

使用原来的 build.gradle 中的脚本已无效，编译时失败，报错：
> Error: android:exported needs to be explicitly specified for <xxxx>. Apps targeting Android 12 and higher are required to specify an explicit value for `android:exported` when the corresponding component has an intent filter defined.

基于上述脚本测试和反馈，目前的结论是：
> 从 Gradle:4.2.0 & gradle-6.7.1-all.zip 开始，TargetSDK 31 下脚本会有异常，因为在 processDebugMainManifest （带有Main） 的阶段，会直接扫描依赖库的 AndroidManifest.xml 然后抛出直接报错，从而进不去 processDebugManifest 任务阶段就编译停止，所以实际上脚本并没有成功运行。

所以此时拿不到 mergerd_manifest 下的文件，因为 mergerd_manifest 下 AndroidManifest.xml 也还没创建成功，没办法进入 task ，也就是该脚本对于 Gradle:4.2.0 无效，于是决定使用编写 Gradle Plugin 来解决问题。

## Gradle:4.2.0 适配 - Android Gradle Plugin
一个 Gradle Plugin 包括：一个唯一的 id 标识、一个执行环境（包括 maven 仓库和依赖）、一个配置项、插件需要实现的功能。那么我们在自定义一个 Gradle Plugin 的时候也应该包括这四部分的内容。现在就从这四方面去说明下怎么创建一个简单的Gradle插件。

### 1.构建 Gradle Plugin 及 唯一标识
Android Studio 暂时还没有提供类似的 Gradle Plugin 快捷方式，那么我们就需要自己来创建这个 Gradle Plugin。
* （1）新建一个 Android Project 就是我们平时新建一个 Android Project 的方式来创建工程，如果在已有工程中创建插件就不需要执行此步骤。
* （2）新建一个 Module 这里也是平常创建 Module 的方式来创建一个 Module。这里可以的 Module 的类型任意，可以是 Phone&Tablet Module 也可以是 Android Library，因为创建该 Module 只是用来放插件的容器，里面的大部分内容都是要删除的。我们命名该 Module 为 AppPlugin，然后将里面的文件除去 build.gradle 和 src/main 目录，其余的全部删除，src/main 目录仅留目录，里面的文件全部删除。
* （3）添加相关的文件目录
    *  1）由于 Gradle 基于 groovy，因此开发一个 Gradle 插件相当于一个 groovy 项目，所以要在 src/main 下创建一个 groovy 的目录
    *  2）groovy 项目又是基于 java，所以后面添加文件的方式和 java 项目类似，我们可以用包的方式管理 java 文件，这里我们创建一个包名为 com.netease.plugin 的目录
    *  3）在 src/main 下创建存放库和名字的配置文件，即 resources/META-INF/gradle-plugins 下创建 com.netease.plugin.properties 文件，**注意这个com.netease.plugin 就为这个自定义插件的名字，也就是唯一id**

### 2.配置Gradle开发环境

在 AppPlugin 的根目录下的 build.gradle 文件添加以下内容：
    apply plugin: 'groovy'
    apply plugin: 'maven'

    dependencies {
        implementation gradleApi()
        implementation localGroovy()
        implementation 'com.android.tools.build:gradle:4.2.0'
    }

    repositories {
        google()
        mavenCentral()
    }

    uploadArchives {
        repositories {
            mavenDeployer {
                pom.groupId = "com.netease.plugin" //定义项目属于哪个组
                pom.artifactId = "AppPlugin"       //定义当前maven项目在组的唯一Id
                pom.version = "1.0.0"              //当前版本号
                //最终通过这三个值来指定该 Gradle 的 classpath 为 'groupId:artifaceId:version' 
                //也就是我们在使用该插件时的依赖的 classpath：com.netease.plugin:AppPlugin:1.0.0
                
                //本地maven地址
                repository(url: uri('../plugins'))
                //提交到远程服务器
                // repository(url:"服务器地址"){
                //    authentication(userName:'admin',password:'admin')
                // }
            }
        }
    }


### 3.添加自定义Gradle的相关代码
（1）在 src/main/groovy/com/netease/plugin 下创建插件的入口文件 ManifestPluginProject.groovy，并且该类要实现 Plugin，代码如下：

    /**
     * Created by Jason on 2022/7/25.
     * <p>
     * 插件入口
     *
     * @author Jason
     */
    class ManifestPluginProject implements Plugin<Project> {
    
        String variantName
    
        @Override
        void apply(Project project) {
            //在sync中无法获取到variantName
            getVariantNameInBuild(project)
            SystemPrint.outPrintln(String.format("Welcome %s ManifestProject", variantName))
            if (isValidVariantName()) {
                addTaskForVariantAfterEvaluate(project)
            }
        }
    
        /**
         * 获取当前变体名
         * (1)在执行build任务的时候,
         * project.gradle.getStartParameter().getTaskRequests()返回的内容:
         * [DefaultTaskExecutionRequest{args=[:wjplugin:assemble, :wjplugin:testClasses,
         *  :manifestplugin:assemble, :manifestplugin:testClasses, :firstplugin:assemble,
         *  :firstplugin:testClasses, :app:assembleHuaweiDebug],projectPath='null'}]
         * 可从该字符串中截取当前的variant，然后在该变体基础上创建各个task.
         * (2)在执行sync任务的时候,
         * project.gradle.getStartParameter().getTaskRequests()返回的内容:[DefaultTaskExecutionRequest{args=[],projectPath='null'}]
         * 解决方案:通过project.extensions.findByType(AppExtension.class)找到一个可用的变体(因为会将所有的变体task都加入到任务队列中),
         * 将该变体作为变体名来执行完sync任务(仅仅为了完成sync任务,没有任何意义,在执行build任务的时候还会通过{@link #getVariantNameInBuild}替换掉逻辑)
         * 但是最理想的解决方案是该在sync的时候,可以不执行该插件(判断逻辑就是获取的variantName为null的时候,{@link #apply()}直接返回即可)
         *
         * TODO 需要验证在debug release多个变体打包过程
         * @param project
         * @return "HuaweiDebug"\"Debug"...
         */
        void getVariantNameInBuild(Project project) {
            String parameter = project.gradle.getStartParameter().getTaskRequests().toString()
            //assemble(\w+)(Release|Debug)仅提取Huawei
            String regex = parameter.contains("assemble") ? "assemble(\\w+)" : "generate(\\w+)"
            Pattern pattern = Pattern.compile(regex)
            Matcher matcher = pattern.matcher(parameter)
            if (matcher.find()) {
                //group（0）就是指的整个串，group（1） 指的是第一个括号里的东西，group（2）指的第二个括号里的东西
                variantName = matcher.group(1)
                SystemPrint.outPrintln(String.format("Real variant name from all variant is \" %s \"", variantName))
            }
            //但是sync时返回的内容:[DefaultTaskExecutionRequest{args=[],projectPath='null'}].
            //所以此时走注释中的(2),实现"则直接但是最理想的解决方案是该在sync的时候,可以不执行该插件"这种方案,则直接隐藏下面的代码
            if (!isValidVariantName()) {
                //从AppExtension中获取所有变体,作为获取当前变体的备用方案
                getValidVariantNameFromAllVariant(project)
            }
        }
    
        /**
         * 获取所有的变体中的一个可用的变体名,仅仅用来保证sync任务可执行而已
         * project.extensions.findByType()有执行时机,所以会出现在getVariantNameInBuild()
         * 中直接调用getVariantNameFromAllVariant()将无法更新variantName
         *
         * @param project
         */
        void getValidVariantNameFromAllVariant(Project project) {
            if (isValidVariantName()) {
                return
            }
            //但是sync时返回的内容:[DefaultTaskExecutionRequest{args=[],projectPath='null'}],其实该过程可以不执行该插件也可以
            //直接从所有的变体中取一个可用的变体名,返回
            project.extensions.findByType(AppExtension.class).variantFilter {
                variantName = it.name.capitalize()
                SystemPrint.outPrintln(String.format("Fake variant name from all variant is \" %s \"", variantName))
                if (isValidVariantName()) {
                    return true
                }
            }
        }
    
        /**
         * 在项目配置完成之后添加task
         * @param project
         */
        void addTaskForVariantAfterEvaluate(Project project) {
            SystemPrint.outPrintln("初始化 AddExportForPackageManifestTask")
            AddExportForPackageManifestTask addExportTask = project.getTasks()
                    .create(AddExportForPackageManifestTask.TAG, AddExportForPackageManifestTask)
            SystemPrint.outPrintln("在项目配置完成后,添加自定义Task......")
            //在项目配置完成后,添加自定义Task
            project.afterEvaluate {
                //为当前变体的task都加入到这个任务队列中。
                //所以通过project.getTasks().each {}去匹配每个task的startsWith&&endsWith的逻辑是一致的
                //并且这种性能会更高
                //直接通过task的名字找到ProcessApplicationManifest这个task
                addExportTaskForPackageManifest(project, addExportTask)
            }
        }
    
        /**
         * 为所有依赖的包的AndroidManifest添加android:exported
         * processHuaweiDebugMainManifest:合并所有依赖包以及主module中的AndroidManifest文件
         * processDebugManifest:为所有变体生成最终AndroidManifest文件
         * 不能使用ProcessDebugManifest.因为processHuaweiDebugMainManifest执行的时候就报错,还未执行到ProcessDebugManifest
         *
         * 1）BTask.dependsOn ATask：先执行完ATask，在执行BTask；
         * 2）BTask.mushRunAfter ATask：先执行完ATask，在执行BTask
         * 3）BTask.mushRunAfter ATask CTask.mushRunAfter ATask：按照ATask、BTask、CTask顺序执行
         * 4）BTask.shouldRunAfter ATask：先执行完ATask，在执行BTask
         *
         * 在整个Gradle构建过程中，通过下面的代码方式对该Task进行禁用：
         * taskActionTask.enabled false
         * @param project
         */
        void addExportTaskForPackageManifest(Project project, AddExportForPackageManifestTask beforeAddTask) {
            //找到processHuaweiDebugMainManifest，在这个之前添加export
            String manifestStr = String.format("process%sMainManifest", variantName)
            SystemPrint.outPrintln(manifestStr + " task dependsOn " + AddExportForPackageManifestTask.TAG)
            ProcessApplicationManifest processManifestTask = project.getTasks().getByName(manifestStr)
            beforeAddTask.setManifestsFileCollection(processManifestTask.getManifests())
            beforeAddTask.setMainManifestFile(processManifestTask.getMainManifest().get())
            processManifestTask.dependsOn(beforeAddTask)
        }
    
        boolean isValidVariantName() {
            variantName != null && variantName.length() > 0
        }
    }

（2）在resources/META-INF/gradle-plugins/com.wj.firstplugin.properties文件下，配置插件的入口类，代码如下：
### 4.插件发布
### 5.使用插件

## 总结






