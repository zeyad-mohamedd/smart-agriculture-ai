# 🌱 Intelligent Computer Aided System for Agriculture Applications

An AI and mobile app system for smart farming. A camera watches the crop, a model detects plant diseases, and a mobile app tells the farmer what the disease is, how to treat it and how to prevent it. A second part reads soil sensors and tells the farmer how much water to use.

🏆 **3rd place** at the International Competition on Smart Innovation Technologies (IC-SIT'2023), organized by the IEEE Egypt AP-S / MTT-S Joint Chapter.

![Ceremony](docs/ieee_ic_sit_2023_ceremony.jpg)

IC-SIT 2023 competition badges for the project, with the prototype greenhouse in the background:

<img src="docs/ieee_ic_sit_2023_badges.jpg" width="320">

## 🎯 Problem

- Crop losses from plant diseases and wireworms that traditional control methods do not catch early.
- Water waste and little supervision of irrigation, which matters more as water becomes scarce.

## 🧩 How it works

| Part | What it does |
|------|--------------|
| 📷 Camera module | An ESP32-CAM takes daily pictures of the crop and sends them for processing. |
| 🧠 AI model | Classifies the pictures to detect diseases. The work focused on cucumber and potato crops for the dataset. |
| 📱 Mobile app | Shows the detected disease, how to treat it, and prevention steps. |
| ☁️ Firebase | Connects the devices and the app. |
| 🌡️ Soil sensors | A NodeMCU board reads soil humidity and temperature with a DHT11 and an LM35 sensor. |
| 💧 Water advice | The app shows the soil readings (temperature, humidity, pH) and gives the amount of water to use. |

## 📱 App screens

| Disease classification | Soil tracker |
|:---:|:---:|
| <img src="docs/app_disease_classification.jpg" width="260"> | <img src="docs/app_tracker.jpg" width="260"> |

## 🏡 Prototype

A greenhouse on a rooftop, with the camera and sensor module mounted inside.

| | |
|:---:|:---:|
| <img src="docs/greenhouse_front.jpg" width="320"> | <img src="docs/greenhouse_angle.jpg" width="320"> |

| Inside the greenhouse | The greenhouse |
|:---:|:---:|
| <img src="docs/greenhouse_sensor.gif" width="240"> | <img src="docs/rooftop_greenhouse.gif" width="240"> |

The clips are short excerpts of footage of the prototype.

## 🗂️ Data

Crop pictures for the dataset were collected through visits to agriculture faculties and the Agricultural Research Center in Egypt.

## 🔮 Future work

Optimize water use in irrigation, a growing concern because of the Nile water situation around the GERD dam.

## 🛠️ Status

This repository currently holds the project overview, the app screens and the prototype media. The source code will be added.

## 📚 Source of the details

The hardware and app description follows the project's pitch video, "Intelligent computer aided systems for agricultural applications".
