Вероятно, вы уже заметили ссылки на примеры сетапа в README этого репозитория, но если вдруг нет - вот они:
- Для 1.7.10: https://github.com/Aizistral-Studios/ForgeWorkspaceSetup/tree/1.7.10-grimmix
- Для 1.12.2: https://github.com/Aizistral-Studios/ForgeWorkspaceSetup/tree/1.12.2-grimmix

Как мы все знаем, пример стоит тысячи слов, и всё такое. Однако, если вы хотите интегрировать Grimoire в уже существующий воркспейс не начиная с пустого шаблона, и по каким-то причинам испытываешь затруднения с пониманием что есть что в примере сетапа - остаток этой статьи для вас.

## В начале, были шенинганы
Дабы сделать всё настолько красиво и чисто насколько возможно, и дабы уберечь вас от возведения мерзости [вроде этой](https://github.com/CrucibleMC/Grimoire-legacy/blob/legacy-1.7.10/build.gradle#L40-L128) в своём билдскрипте, мы создали специальный Gradle-плагин делающий всё необходимое для установки и корректной работы Grimoire и Mixin в вашем воркспейсе. Носящий гордое имя [Grimoire Shenanigans](https://github.com/Aizistral-Studios/Grimoire-Shenanigans), он служит и как инструмент в нашем тулчейне, и как символ нашего превосходства. Если вам будет интересно узнать больше о его возможностях, можете пойти навестить его репозиторий, но это не обязательно.

Шаги для добавления его в ваш билд предельно просты:
1. Добавьте репозиторий `https://github.com/juanmuscaria/maven/raw/master` в список репозиториев в блоке `buildscript`(если ещё нет);
2. Добавьте зависимость Grimoire Shenanigans в блок `dependencies` <u>всё так же в блоке `buildscript`</u>, например как-то так:
```groovy 
classpath 'com.integral.grimoire:GrimoireShenanigans:[1.5.3,)'
```
3. Примените плагин `grimoire-shenanigans` где-то после `forge`;
4. Откройте файл `gradle.properties`, или создайте если ещё нет. Здесь вам нужно определить одно конкретное свойства: `mixinRefmapName`, которое будет отражать имя вашей рефмапы. Например: `mixinRefmapName=supermod.refmap.json`, или `mixinRefmapName=mixinstuff/supermod.refmap.json` если ложить её в корень jar'ника кажется не очень хорошей идеей. Убедитесь что вы используете эту же рефмапу в вашей миксин-конфигурации, и переходите к следующему шагу;
4. Выполните IDE-специфический таск чтобы насетапить проект для вашей IDE, `eclipse` или `idea`;
5. Дело сделано. Теперь Grimoire находится в списке ваших библиотек, и всё необходимое уже сконфигурировано и готово к использованию.


Да, теперь вы можете открывать свою IDE, и делать "mixins go *brrrrr*"... как только прочитаете вторую статью, объясняющую как делать это правильно: [Introduction to Mixin Configuration Management](https://github.com/Aizistral-Studios/Grimoire/wiki/Introduction-to-Mixin-Configuration-Management)

Уф. Это было почти легко, правда? Правда?.. 

Ладно, я конечно же осознаю что не всё всё поняли. И так как я потратил куда больше часов пытаясь сделать Grimoire настолько доступным для всех насколько реалистически возможно, могу потратить и ещё пару.

## Пошаговый гайд
Итак, предположим что вы начинаете с файлом `build.gradle` который выглядит как-то так:
```groovy
buildscript {
    repositories {
        mavenCentral()
        maven {
            name = "forge"
            url = "http://files.minecraftforge.net/maven"
        }
        maven {
            name = "sonatype"
            url = "https://oss.sonatype.org/content/repositories/snapshots/"
        }
    }
    dependencies {
        classpath 'net.minecraftforge.gradle:ForgeGradle:1.2-SNAPSHOT'
    }
}

apply plugin: 'forge'

version = "1.0"
group= "com.yourname.modid"
archivesBaseName = "modid"

minecraft {
    version = "1.7.10-10.13.4.1614-1.7.10"
    runDir = "eclipse"
}

dependencies {
	// NO-OP
}

processResources {
    inputs.property "version", project.version
    inputs.property "mcversion", project.minecraft.version

    from(sourceSets.main.resources.srcDirs) {
        include 'mcmod.info'
        expand 'version':project.version, 'mcversion':project.minecraft.version
    }
        
    from(sourceSets.main.resources.srcDirs) {
        exclude 'mcmod.info'
    }
}
```

Он может отличаться зависимо от того используете вы или нет мой конкретный [форк ForgeGradle](https://github.com/juanmuscaria/ForgeGradle) (а использовать его очень даже стоит), но в таком случае всё будет только проще. Здесь мы предполагаем стандартный случай более-менее нетронутого билдскрипта поставляемого с последними 1.7.10 версиями Forge. Если вы на 1.12.2, или в вашем билдскрипте происходит ещё какой-то движ - не переживайте, шаги будут точно теми же, то что мы делаем здесь - исключительно в целях демонстрации.

### 1. Добавляем репозиторий
Пока что нас волнует только блок `buildscript`, который этот:
```groovy
buildscript {
    repositories {
        mavenCentral()
        maven {
            name = "forge"
            url = "http://files.minecraftforge.net/maven"
        }
        maven {
            name = "sonatype"
            url = "https://oss.sonatype.org/content/repositories/snapshots/"
        }
    }
    dependencies {
        classpath 'net.minecraftforge.gradle:ForgeGradle:1.2-SNAPSHOT'
    }
}
```

Добавим вышеупомянутый репозиторий `https://github.com/juanmuscaria/maven/raw/master` в этот блок. Просто засовываем его меж других репозиториев объявленных здесь же, вроде `forge` или `sonatype`:
```groovy
buildscript {
    repositories {
        mavenCentral()
        maven {
            name = "forge"
            url = "http://files.minecraftforge.net/maven"
        }
        maven {
            name = "sonatype"
            url = "https://oss.sonatype.org/content/repositories/snapshots/"
        }
        maven {
            name = "github"
            url = "https://github.com/juanmuscaria/maven/raw/master"
        }
    }
    dependencies {
        classpath 'net.minecraftforge.gradle:ForgeGradle:1.2-SNAPSHOT'
    }
}
```
Не так уж и сложно, правда? Если что `github` - имя произвольное, вы можете назвать этот репозиторий как хотите. Попробуйте `fantabulouspony` или `covidneverends` если хотите увеличить веселье не затрагивая функционал.

### 2. Добавляем зависимость от плагина
Теперь настало время объявить зависимость от плагина Grimoire Shenanigans. Не буду задерживать вас на этом, так как всё что вам нужно сделать - вставить единственную линию кода в блоке `dependecies` внутри блока `buildscript`:
```groovy
buildscript {
    repositories {
        mavenCentral()
        maven {
            name = "forge"
            url = "http://files.minecraftforge.net/maven"
        }
        maven {
            name = "sonatype"
            url = "https://oss.sonatype.org/content/repositories/snapshots/"
        }
        maven {
            name = "github"
            url = "https://github.com/juanmuscaria/maven/raw/master"
        }
    }
    dependencies {
        classpath 'net.minecraftforge.gradle:ForgeGradle:1.2-SNAPSHOT'
	classpath 'com.integral.grimoire:GrimoireShenanigans:[1.5.3,)'
    }
}
```

Не обязательно иметь именно `[1.5.3,)` после последнего двуеточия, вы можете вставить просто `1.5.3` или любую существующую версию Grimoire Shenanigans, если знаете что делаете. Запчасть `[,)`, однако, гарантирует что если более современная версия плагина чем 1.5.3 доступна - она будет автоматически использована без необходимости снова вручную редактировать ваш `build.gradle`.

### 3. Применяем плагин
Ещё проще чем предыдущий шаг. Взгляните на эту часть нашего примерочного `build.gradle`:
```groovy
...
}

apply plugin: 'forge'

version = "1.0"
...
```

Мы хотим применить Grimoire Shenanigans сразу после применения плагина `forge`. Так и поступаем:
```groovy
...
}

apply plugin: 'forge'
apply plugin: 'grimoire-shenanigans'

version = "1.0"
...
```

### 4. Задаём имя mixin-рефмапы
Ох, а вот это тяжёлая часть. Если вы клепаете моды на 1.7.10 или 1.12.2 с одной из стандартных поставок MDK, в наиболее вероятном сценарии такой штуки как `gradle.properties` нет нигде в пределах вашего проекта. Однако, это легко исправить - просто создайте её сами. Само собой, я не буду показывать вам как создать файл; в случае если вы понятия не имеете как - рассмотрите возможность поработать над вашим компьютерным образованием прежде чем писать моды.

Всё что вам нужно держать в уме - это назвать ваш новосозданный файл именно `gradle.properties`, и положить его в точно ту же папку где покоится `build.gradle`. Затем откройте его текстовым редактором по вашему вкусу, и узрите идеальное, чистое, неосквернённое полотно что ещё не было испорчено ни человеком, ни машиной. Я рекомендую восхищаться им от двух до трёх часов, но вы можете подкорректировать выделение времени в зависимости от собственных предпочтений.

К сожалению, как только ваше время истечёт - вам придётся собственноручно убить чистую красоту и невинность перед вами, пролив на неё нечестивые машиночитабельные письмена, которые могут выглядеть как-то так:
```groovy
mixinRefmapName=supermod.refmap.json
```

...может показаться, что это лишь одна маленькая строка, но хаос посеян, и урон уже не обратить. С этого момента нет пути назад, и никакое раскаяние не очистит вашу душу от чудовищного греха что вы, ничего не подозревая, совершили. Вы будете жить, зная, что день расплаты придёт - так же неотвратимо, как солнце взойдёт на небосводе в ранний час.

В случае если у вас уже есть `gradle.properties` в вашем проекте, всё обстоит немного проще - просто добавьте ту самую строку `mixinRefmapName=supermod.refmap.json` в конце вашего существующего файла. Опять-таки, часть `supermod.refmap` - произвольная, и вы можете назвать свою рефмапу как сами пожелаете. Просто не забудьте указать её правильно в вашей `.json` mixin-конфигурации, и всё будет хорошо.

### 5. Выполняем IDE-специфический таск сетапа
Последний шаг настолько прост, насколько возможно. В зависимости от вашей OS вам нужно открыть либо командную строку Windows, либо Linux-терминал, но в конечном счёте и там и там вы будете делать то же самое. Впишите либо `gradlew idea`, если вы следуете путём большинства, либо `gradlew eclipse` если приняли путь немногих. Обождите... и готово!

Наверное. Если только вы не столкнулись с какой-то ошибкой при выполнении команды, или не запороли чего-нибудь в билдскрипте во время предыдущих шагов. В худшем случае - можете посетить канал **#russian-branch** на нашем [Discord-сервере](https://discord.gg/fuWK8ns), и мы отправим за вами помощь.