# 🌱 Intelligent Computer Aided System for Agriculture Applications

An AI and mobile app system for smart farming. A camera watches the crop, a model detects plant diseases, and a mobile app tells the farmer what the disease is, how to treat it and how to prevent it. A second part reads soil sensors and tells the farmer how much water to use.

🏆 **3<sup>rd</sup> place** at the International Competition on Smart Innovation Technologies (IC-SIT'2023), organized by the IEEE Egypt AP-S / MTT-S Joint Chapter.

<img src="docs/ieee_ic_sit_2023_ceremony.jpg" alt="IC-SIT 2023 award ceremony" width="100%">

## 🎥 Pitch video

[▶️ Watch the pitch video](docs/pitch_video.mp4) (2 minutes). It explains the problem, the greenhouse, the sensors and the app.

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
| Detected disease result | Soil readings and water advice |

## 🏡 Greenhouse prototype

A greenhouse on a rooftop, with the camera and sensor module mounted inside.

| View 1 | View 2 |
|:---:|:---:|
| <img src="docs/greenhouse_view_1.jpg" width="300"> | <img src="docs/greenhouse_view_2.jpg" width="300"> |

| Inside the greenhouse | Around the greenhouse |
|:---:|:---:|
| <img src="docs/greenhouse_sensor.gif" width="240"> | <img src="docs/rooftop_greenhouse.gif" width="240"> |
| Camera and sensor module | Short footage of the prototype |

## 🛠️ Behind the scenes

Building the greenhouse: filling the soil, cutting and drilling the wooden frame, painting the frame and planting.

| Filling the soil | Drilling the frame | Painting the frame | Planting |
|:---:|:---:|:---:|:---:|
| <img src="docs/soil_filling.gif" width="180"> | <img src="docs/wood_frame_drilling.gif" width="180"> | <img src="docs/frame_painting.gif" width="180"> | <img src="docs/planting.gif" width="180"> |

## 🏆 Competition

| At the workstations | Competition badges |
|:---:|:---:|
| <img src="docs/workstations.jpg" width="240"> | <img src="docs/ieee_ic_sit_2023_badges.jpg" width="240"> |
| Working on the project data | Badges with the greenhouse in the background |

## 🤝 Data collection

| Meeting at the research institute |
|:---:|
| <img src="docs/research_institute_meeting.jpg" width="260"> |
| Meeting with Prof. Dr. Osama Mohamed Seif El-Din, Horticulture Research Institute, where crop data for the project was collected. |

## 🗂️ Data

Crop pictures for the dataset were collected through visits to agriculture faculties and the Agricultural Research Center in Egypt.

## 🔮 Future work

Optimize water use in irrigation, a growing concern because of the Nile water situation around the GERD dam.

## 📌 Status

This repository currently holds the project overview, the app screens, the video and the prototype media. The source code will be added.

## 📚 Source of the details

The hardware and app description follows the project's pitch video, "Intelligent computer aided systems for agricultural applications".
