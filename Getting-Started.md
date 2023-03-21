# Getting Started Guide for Devs

## Prerequisites
* SailfishOS SDK is installed and set up
* sfdk command is available in your environment
* Read  
  https://docs.sailfishos.org/Develop/Apps/Tutorials/Building_packages_-_advanced_techniques/

## Setting up the build engine
* Get the name of your build target  
  sfdk tools list
  It will be something like SailfishOS-4.5.0.18-aarch64 
* Add the repository to the build target  
  sfdk tools target exec SailfishOS-4.5.0.18-aarch64 ssu ar qt515 https://repo.sailfishos.org/obs/home:/rinigus:/qt515:/packaging/sailfish_latest_aarch64/   
  sfdk tools target exec SailfishOS-4.5.0.18-aarch64 ssu ur  
  sfdk tools target exec SailfishOS-4.5.0.18-aarch64 zypper ref 

## Configuring the project
* Clone the sample cpp/qml app  
  git clone https://github.com/sailfishos/sample-app-cppqml
  cd sample-app-cppqml
* Edit the RPM .spec file  
  Change the Requires/BuildRequires to  
```  
Requires:       opt-qt5-qtquickcontrols2 >= 5.15.8
Requires:       qt-runner
BuildRequires:  opt-qt5-qtdeclarative-devel >= 5.15.8
BuildRequires:  opt-qt5-qtquickcontrols2-devel >= 5.15.8
BuildRequires:  desktop-file-utils
```
* Edit main.cpp to use plain Qt, not libsailfishapp
```
#include <QGuiApplication>
#include <QQmlApplicationEngine>


int main(int argc, char *argv[])
{
#if QT_VERSION < QT_VERSION_CHECK(6, 0, 0)
    QCoreApplication::setAttribute(Qt::AA_EnableHighDpiScaling);
#endif
    QGuiApplication app(argc, argv);

    QQmlApplicationEngine engine;
    const QUrl url(QStringLiteral("qrc:/main.qml"));
    QObject::connect(&engine, &QQmlApplicationEngine::objectCreated,
                     &app, [url](QObject *obj, const QUrl &objUrl) {
        if (!obj && url == objUrl)
            QCoreApplication::exit(-1);
    }, Qt::QueuedConnection);
    engine.load(url);

    return app.exec();
}
```
* Edit main.qml to use QtQuickControls2
```
import QtQuick 2.15
import QtQuick.Window 2.15
import QtQuick.Controls 2.15

Window {
    visible: true
    title: qsTr("QQC2 Test")

    Column {
        Text {
            text: "QQC2 Test"
        }

        Button{
            text: "Red"
            onClicked: {
                rect.color = "red"
            }
        }
        Button {
            text: "Blue"
            onClicked: {
                rect.color = "blue"
            }
        }
        Rectangle {
            id: rect
            width: 100
            height: 100
        }
    }
}
```
* Set the default target  
```
sfdk config target=SailfishOS-4.5.0.18-aarch64
```
* Build the project  
```
sfdk build
```