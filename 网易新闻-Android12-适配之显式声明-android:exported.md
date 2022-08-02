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
### 1.构建 Gradle Plugin Moudle
创建 Moudle 用于编写 Android Gradle Plugin，
### 2.配置Gradle开发环境
### 3.添加自定义Gradle的相关代码
### 4.插件发布
### 5.使用插件

## 总结






