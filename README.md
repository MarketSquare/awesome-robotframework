<!--lint disable double-link-->
<!-- Repeated "back to top" (#contents) and core-domain links (robotframework.org, robocon.io) are intentional. -->

# Awesome Robot Framework [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
![Build Status](https://github.com/marketsquare/awesome-robotframework/actions/workflows/ci.yml/badge.svg)

[<img src="https://raw.githubusercontent.com/marketsquare/awesome-robotframework/master/robot_framework_logo_new.png" align="right" width="86">](https://robotframework.org/)

> A curated list of awesome Robot Framework resources and libraries


Entries marked *No updates since YYYY.* have had no commits or releases for at least three years; *Archived; no updates since YYYY.* means the upstream repository is archived. They stay listed because they may still work or serve as a reference, but expect no support.

## Contents

- [Robot Framework](#robot-framework)
  - [Robot Framework Foundation](#robot-framework-foundation)
- [Community](#community)
- [Libraries](#libraries)
  - [Core](#core)
  - [App/Mobile](#appmobile)
  - [Cloud and Devops](#cloud-and-devops)
  - [Data](#data)
  - [Database](#database)
  - [Embedded](#embedded)
  - [Fieldbus](#fieldbus)
  - [File Handling](#file-handling)
  - [Frameworks](#frameworks)
  - [GUI And Applications](#gui-and-applications)
  - [Identity Management](#identity-management)
  - [IoT](#iot)
  - [Messaging/Communication](#messagingcommunication)
  - [Monitoring](#monitoring)
  - [Screenshots](#screenshots)
  - [System and Network Management](#system-and-network-management)
  - [Testing And Debugging](#testing-and-debugging)
  - [Visual Testing](#visual-testing)
  - [Web Testing](#web-testing)
- [Integrations and Examples](#integrations-and-examples)
  - [Integrations](#integrations)
  - [Network Testing](#network-testing)
  - [Remote Library Examples](#remote-library-examples)
  - [Custom Library Examples & Usage](#custom-library-examples--usage)
- [Tools](#tools)
  - [Built-in Tools](#built-in-tools)
  - [Advanced Testing Tools](#advanced-testing-tools)
  - [Build Tools](#build-tools)
  - [Toolkits](#toolkits)
  - [Enterprise Platforms](#enterprise-platforms)
  - [Containerization](#containerization)
  - [Development and Editing Tools](#development-and-editing-tools)
  - [Reporting Tools](#reporting-tools)
  - [AI Tools](#ai-tools)
  - [Execution Tools](#execution-tools)
  - [(Interactive) Learning Tools](#interactive-learning-tools)
- [Resources](#resources)
  - [Robocon](#robocon)
  - [Wrobocon](#wrobocon)
  - [Theses](#theses)
- [Trainings](#trainings)

## Robot Framework

- [Official Website](https://robotframework.org) - The official Robot Framework Website.
- [Guides](https://docs.robotframework.org/docs) - The Robot Framework guides, with examples and explanations on how to use Robot Framework.
- [RFCP](https://robotframework.org/robotframework-RFCP-syllabus/) - The syllabus for the Robot Framework Certified Professional Exam.
- [Robocon](https://www.robocon.io) - The Premier Robot Framework conference, generally held in February.
- [Standard Libraries](https://robotframework.org/robotframework/#standard-libraries) - The standard set of Robot Framework Libraries, included with Robot Framework. Also known as "Core Libraries".
- [Style Guide](https://docs.robotframework.org/docs/style_guide) - A community driven set of sensible rules to write your Robot Framework code.
- [User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html) - Reference manual explaining all Robot Framework features in detail.

### Robot Framework Foundation

The Robot Framework Foundation is a non-profit organization that supports the development and maintenance of the Robot Framework, an open-source automation tool used for acceptance testing and robotic process automation. The foundation sponsors bug fixes, ecosystem projects, reviews community contributions, and manages the framework's infrastructure, encouraging users to contribute to its ongoing development.

- [Robot Framework Foundation](https://robotframework.org/foundation) - Join the Robot Framework Foundation.

**[⬆ back to top](#contents)**

## Community

- [MarketSquare](https://marketsquare.github.io/) - A community run collection of repositories for Robot Framework.
- [Slack](https://slack.robotframework.org/) - Official Robot Framework Slack Channel.
- [Forum](https://forum.robotframework.org/) - Official Robot Framework forum.
- [LinkedIn](https://www.linkedin.com/groups/3710899/) - The Robot Framework Linkedin Group.

**[⬆ back to top](#contents)**

## Libraries

### Core

- [BuiltIn](https://robotframework.org/robotframework/latest/libraries/BuiltIn.html) - Contains generic often needed keywords. Imported automatically and thus always available.
- [Collections](https://robotframework.org/robotframework/latest/libraries/Collections.html) - Contains keywords for handling lists and dictionaries.
- [DateTime](https://robotframework.org/robotframework/latest/libraries/DateTime.html) - Supports creating and verifying date and time values as well as calculations between them.
- [Dialogs](https://robotframework.org/robotframework/latest/libraries/Dialogs.html) - Supports pausing the test execution and getting input from users.
- [OperatingSystem](https://robotframework.org/robotframework/latest/libraries/OperatingSystem.html) - Enables performing various operating system related tasks.
- [Process](https://robotframework.org/robotframework/latest/libraries/Process.html) - Supports executing processes in the system.
- [Screenshot](https://robotframework.org/robotframework/latest/libraries/Screenshot.html) - Provides keywords to capture and store screenshots of the desktop.
- [String](https://robotframework.org/robotframework/latest/libraries/String.html) - Library for manipulating strings and verifying their contents.
- [Telnet](https://robotframework.org/robotframework/latest/libraries/Telnet.html) - Supports connecting to Telnet servers and executing commands on the opened connections.
- [XML](https://robotframework.org/robotframework/latest/libraries/XML.html) - Library for verifying and modifying XML documents.

### App/Mobile

- [ADB Library](https://github.com/ganesanluna/ADBLibrary) - Library that provides Android Debug Bridge (ADB) functionalities for automated testing and device control.
- [Android Library](https://github.com/lovelysystems/robotframework-androidlibrary) ([Keywords](http://www.lovelysystems.com/robotframework-androidlibrary/AndroidLibrary.html)) - Library for all your Android automation needs. It uses Calabash Android internally. *Archived; no updates since 2016.*
- [Appium Library](https://github.com/serhatbolsu/robotframework-appiumlibrary) - Library for Android- and iOS-testing. It uses Appium internally.
- [crosslocator](https://github.com/julien-becheny/crosslocator) - Define a UI selector once and resolve it per platform (Android, iOS, iPadOS, Windows). Framework-agnostic, with Robot Framework keywords (`Set Current Platform`, `Resolve Locator`).
- [iOS Library](https://github.com/lovelysystems/robotframework-ioslibrary) - Library for all your iOS automation needs. It uses Calabash iOS Server internally. *Archived; no updates since 2015.*
- [Maestro Library](https://github.com/ai94iq/robotframework-maestrolibrary) - Android and iOS testing driven by Maestro, with AppiumLibrary-style keywords and locators. No Appium server or capabilities to manage.
- [Optics](https://github.com/mozarkai/optics-framework) - Android, iOS, TV and web testing through Appium, Selenium or Playwright, imported as `optics_framework.optics.Optics`. Element lookup falls back from XPath to text, OCR and image matching.
- [MobileWright](https://github.com/MarketSquare/robotframework-mobilewright) - Drive iOS/Android devices via mobilecli.

### Cloud and Devops

- AWS
  - [AWS](https://pypi.org/project/robotframework-aws/) - Keywords for interacting with AWS services in your test suites.
  - [DynamoDBSQL Library](https://github.com/rickypc/robotframework-dynamodbsqllibrary) - An Amazon AWS DynamoDB big data testing library for Robot Framework with SQL-like DSL.
- [Jenkins](https://pypi.org/project/robotframework-jenkins/) - Interact with Jenkins.
- [Webpack](https://pypi.org/project/robotframework-webpack/) - Control Webpack dev servers. *No updates since 2018.*
- [Kubernetes](https://pypi.org/project/robotframework-kubelibrary/) - Keywords for interacting with the [Kubernetes API](https://kubernetes.io/).
- [Terraform](https://pypi.org/project/robotframework-terraformlibrary/) - Infrastructure as Code via [Terraform](https://developer.hashicorp.com/terraform) and [OpenTofu](https://opentofu.org/).
- [Testcontainers](https://github.com/DudeNr33/robotframework-testcontainers) - Keywords for Testcontainers.

### Data

- [Mimesis Library](https://github.com/sinanerdinc/robotframework-mimesislibrary) - Multi-locale synthetic test data generation.
- [Datetime-TZ](https://pypi.org/project/robotframework-datetime-tz/) - Date/time with locales and time zones. *No updates since 2019.*
- [Excel Library](https://github.com/NaviNet-OSS/robotframework-excellibrary) - Library which provides keywords to allow opening, reading, writing and saving Excel files. *No updates since 2022.*
- [Excel10library](https://pypi.org/project/robotframework-excel10library/) - Basic control over Excel10 (xlsx) files. *No updates since 2018.*
- [Excel Lib](https://pypi.org/project/robotframework-excellib/) - Work with Excel documents. *Archived; no updates since 2020.*
- [ExcelSage](https://pypi.org/project/robotframework-excelsage/) - Structured Excel handling and validation for test automation use cases.
- [JSON Library](https://github.com/robotframework-thailand/robotframework-jsonlibrary) ([Keywords](https://robotframework-thailand.github.io/robotframework-jsonlibrary/)) - Manipulate and query JSON documents using JSONPath.
- [JSON Schema Library](https://github.com/jstaffans/robotframework-jsonschemalibrary) - JSON Schema validation library for Robot Framework. *No updates since 2019.*
- [JSON Validator](https://pypi.org/project/robotframework-jsonvalidator/) - JSON validation based on JSONSchema, JSONPath, JSONSelect. *Archived; no updates since 2019.*
- [String Format](https://pypi.org/project/robotframework-stringformat/) - String formatting. *No updates since 2018.*
- [SynData](https://pypi.org/project/robotframework-syndata/) - Library for generating synthetic test data with logging and a "playback function".
- [XML Validator](https://pypi.org/project/robotframework-xmlvalidator/) - A Robot Framework library for validating XML files against XSD schemas.
- [Faker](https://github.com/MarketSquare/robotframework-faker) - Keyword wrapper around Faker for generating fake test data.
- [TestDataTable](https://github.com/damies13/TestDataTable) - Shared data table store for passing test data between parallel or distributed test runs.
- [Table Library](https://github.com/imbus/robotframework-tablelibrary) - Handle tabular data formats such as CSV, Excel and Parquet.
- [CSV Library](https://github.com/s4int/robotframework-CSVLibrary) - Keyword library for CSV files.
- [JSON Schema Validator](https://github.com/MarketSquare/robotframework-jsonschemavalidator) - Validate JSON documents against JSON Schemas with clear diagnostics.
- [JSON Query](https://github.com/otemek/robotframework-jsonquery) - Parse JSON files.
- [Paylo](https://github.com/angel-valdezzz/robotframework-paylo) - Type-preserving JSON payload templates.

### Database

- [Cassandracql Library](https://pypi.org/project/robotframework-cassandracqllibrary/) - Execute CQL statements in Cassandra Database. *Archived; no updates since 2020.*
- [Couchbase Library](https://pypi.org/project/robotframework-couchbaselibrary/) - Work with Couchbase. *Archived; no updates since 2020.*
- [Couchbase Manager](https://pypi.org/project/robotframework-couchbasemanager/) - Manage Couchbase server. *Archived; no updates since 2019.*
- [Database Library](https://github.com/MarketSquare/Robotframework-Database-Library) - Python based library for database testing. Works with any Python interpreter, including Jython.
- [Database Library (SQLAlchemy)](https://pypi.org/project/robotframework-databaselib/) - Database lib based on SQLAlchemy. *No updates since 2019.*
- [Keepass Library](https://pypi.org/project/robotframework-keepasslibrary/) - Work with KeePass databases.
- [MongoDB Library](https://github.com/iPlantCollaborativeOpenSource/Robotframework-MongoDB-Library#readme) - Library for interacting with MongoDB using pymongo. *No updates since 2019.*
- [MongoDB Library (pymongo 4)](https://github.com/MobyNL/robotframework-mongodblibrary) ([Keywords](https://mobynl.github.io/robotframework-mongodblibrary/)) - MongoDB testing built on pymongo 4, with named connections, query and update operators, indexes, and retrying assertions.
- [OracleDB Library](https://github.com/adeliogullari/robotframework-oracledb-library) - Work with Oracle databases. *No updates since 2023.*
- [Postgresqldb Library](https://pypi.org/project/robotframework-postgresqldb/) - Work with PostgresSQL databases. *Archived; no updates since 2019.*
- [Redis Library](https://github.com/robotframework-thailand/robotframework-redislibrary) ([Keywords](https://robotframework-thailand.github.io/robotframework-redislibrary/RedisLibrary.html)) - Keywords for accessing and manipulating in-memory data on Redis.
- [Tarantool Library](https://pypi.org/project/robotframework-tarantoollibrary/) - Work with Tarantool DB. *Archived; no updates since 2019.*

### Embedded

- [CncLibrary](https://github.com/Eficode/robotframework-cnclibrary) - Control a ShapeOko 2 CNC-milling machine (controlled by Arduino based grbl motion controller connected to Raspberry Pi 2 with camera module). *No updates since 2015.*
- [Construct](https://github.com/MarketSquare/robotframework-construct) - Build and parse binary data.
- [HPI Library](https://github.com/kontron/robotframework-hpilibrary) - Interface processors using the Hardware Platform Interface (HPI) specification. *No updates since 2016.*
- [IPMI Library](https://github.com/kontron/robotframework-ipmilibrary) - Interface hardware using the Intelligent Platform Management Interface (IPMI) specification.
- [RobotFramework_DBus](https://github.com/test-fullautomation/robotframework-dbus) - Library for DBus test automation.
- [RobotFramework_DoIP](https://github.com/test-fullautomation/robotframework-doip) - Designed for interacting with Electronic Control Units (ECUs) using the Diagnostics over Internet Protocol (DoIP).
- [RobotFramework_UDS](https://github.com/test-fullautomation/robotframework-uds) - Sending UDS (UnifiedDiagnostic Services) requests and interpreting responses from automotive electronic control units (ECUs).
- [PySerial Library](https://github.com/reharish/robotframework-pyserial) - Serial port interface using pySerial.
- [SerialLibrary](https://github.com/whosaysni/robotframework-seriallibrary) - Serial port interface. *No updates since 2022.*

### Fieldbus

- [CAN UDS Library](https://github.com/Openwide-Ingenierie/robotframework-can-uds-library) - Library for CAN BUS communication. *No updates since 2020.*
- [ModbusLibrary](https://github.com/Legrandgroup/robotframework-modbuslibrary) - Modbus library. *No updates since 2019.*

### File Handling

- [Archive Library](https://github.com/MarketSquare/robotframework-archivelibrary) - Library for handling zip- and tar-archives.
- [File Watcher Library](https://github.com/deekshith-poojary98/robotframework-filewatcher) - Library for monitoring file creation, modification, deletion, and stability using native OS filesystem events.
- [OpenAFS Library](https://pypi.org/project/robotframework-openafslibrary/) - Test library for the OpenAFS distributed filesystem.
- [UNIX Filesystem Library](https://github.com/ChrisHirsch/robotframework-unixfilesystem) - Unix filesystem testing for Robot Framework. *No updates since 2021.*

### Frameworks

- [AngularJS Library](https://github.com/MarketSquare/robotframework-angularjs) - An AngularJS extention library to Robotframework's Selenium2Library.
- [Camunda Library](https://github.com/MarketSquare/robotframework-camunda) ([Keywords](https://robotframework-camunda-demos.gitlab.io/robotframework-camunda-mirror/latest/keywords/camundalibrary/)) - Test BPMN workflows running on Camunda 7.
- [DjangoLibrary](https://kitconcept.github.io/robotframework-djangolibrary/DjangoLibraryDocs.html) - Library for Django, a Python web framework.
- [Drupal Library](https://github.com/alterway/robotframework-drupallibrary) - Library targeting Drupal sites, built on top of Selenium2Library. *No updates since 2014.*
- [Gherkin Parser](https://github.com/robotcodedev/robotframework-gherkin-parser) - Parse and run Gherkin `.feature` files as Robot Framework tests.
- [JupyterLibrary](https://github.com/robots-from-jupyter/robotframework-jupyterlibrary) ([Keywords](https://robotframework-jupyterlibrary.readthedocs.io/en/stable/KEYWORDS.html)) - Test Jupyter Notebook and JupyterLab end-user applications and extensions.
- [React Library](https://pypi.org/project/robotframework-react/) - Work with React.js based web applications. *No updates since 2018.*
- [plone.app.robotframework](https://github.com/plone/plone.app.robotframework) - Resources and tools for writing functional Selenium tests for Plone CMS and its add-ons.
- [RPA Framework](https://github.com/robocorp/rpaframework) - Collection of open-source libraries and tools for RPA.

### GUI And Applications

- [FlaUI](https://github.com/GDATASoftwareAG/robotframework-flaui) - Windows GUI testing library for applications based on Win32, WinForms, WPF or Store Apps.
- [AutoIt Library](https://code.google.com/archive/p/robotframework-autoitlibrary/) - Windows GUI testing library that uses AutoIt freeware tool as a driver.
- [Eclipse Library](https://github.com/lcarbonn/robotframework-eclipselibrary) - Library for testing Eclipse RCP applications using SWT widgets.
- [Robot Framework Mainframe 3270 Library](https://github.com/MarketSquare/Robot-Framework-Mainframe-3270-Library) ([Keywords](https://raw.githack.com/MarketSquare/Robot-Framework-Mainframe-3270-Library/master/doc/Mainframe3270.html)) - Interact with IBM Mainframe applications over a 3270 terminal connection.
- [OKW4Robot](https://github.com/Hrabovszki1023/robotframework-okw4robot) - Driver-agnostic keyword library for GUI test automation. One unified set of keywords for Web (Selenium), Java Swing and more — drivers are pluggable.
- [PlatynUI](https://github.com/imbus/robotframework-platynui) - Cross-platform desktop UI automation library using native accessibility APIs (UI Automation, AT-SPI2, macOS Accessibility), with an included spy tool. *Not yet recommended for production use.*
- [Remote Swing Library](https://github.com/MarketSquare/remoteswinglibrary) - Robot Framework library for testing and connecting to a java process and using SwingLibrary.
- [RoboSAPiens](https://github.com/imbus/robotframework-robosapiens) - SAP GUI Automation for Humans.
- [SapGui Library](https://github.com/frankvanderkuur/robotframework-sapguilibrary) - Automate the SAP GUI Desktop client. *No updates since 2022.*
- [Swing Library](https://github.com/MarketSquare/SwingLibrary) ([Keywords](https://marketsquare.github.io/SwingLibrary/SwingLibrary-2.3.0.html)) - Library for testing Java applications with Swing GUI.
- [WhiteLibrary](https://github.com/Omenia/robotframework-whitelibrary) ([Keywords](http://omenia.github.io/robotframework-whitelibrary/keywords.html)) - Automates Windows GUI applications by wrapping the White automation framework.
- [Zoomba](https://pypi.org/project/robotframework-zoomba/) - Collection of testing libraries spanning GUI, REST/SOAP API, and Windows Desktop automation.
- [JavaFXLibrary](https://github.com/eficode/JavaFXLibrary) - Library for JavaFX application automation based on TestFX.
- [QtExpert](https://github.com/tulasirm6/robotframework-qtexpert) - Automate and test Qt5/Qt6 desktop applications.
- [JavaGUI](https://github.com/manykarim/robotframework-javaui) - Steer Java UI applications.
- [AppiumWindows](https://github.com/nguyenvanhuy0612/robotframework-appiumwindows) - Windows desktop automation, process execution and remote operations.
- [SAPFX](https://github.com/CyrilM29/robotframework-sapfx) - SAP test automation across SAP GUI, Fiori/SAPUI5 and APIs.
- [OdooFX](https://github.com/CyrilM29/robotframework-odoofx) - Odoo test automation.
- [QConnect WinApp](https://github.com/test-fullautomation/robotframework-qconnect-winapp) - QConnectBase extension for testing Windows app GUIs.
- [Magik](https://github.com/lczub/robotframework-magik) - High-level keywords for testing Smallworld Magik images.
- [RPALite](https://github.com/jieliu2000/RPALite) - Open-source RPA library for Python and Robot Framework.

### Identity Management

- [OimClient Library](https://github.com/jrkoiter/robotframework-oimclientlibrary) - Oracle Identity Manager testing. *No updates since 2022.*
- [Crypto](https://github.com/Snooz82/robotframework-crypto) - Securely handle credentials.
- [PGP](https://github.com/ohmrefresh/robotframework-pgp) - PGP/GPG encryption and decryption.

### IoT

- [Cumulocity Library](https://github.com/thin-edge/robotframework-c8y) - Library for Cumulocity.
- [ROS2 Library](https://github.com/bekirbostanci/ros2_robotframework) - Library for ROS2 (Robot Operating System 2) integration and testing.
- [thin-edge/robotframework-aws](https://github.com/thin-edge/robotframework-aws) - AWS Robotframework library for testing thin-edge.io with AWS.
- [thin-edge/robotframework-devicelibrary](https://github.com/thin-edge/robotframework-devicelibrary) - AWS Robotframework library for testing thin-edge.io devices.

### Messaging/Communication

- [BonjourLibrary](https://github.com/Legrandgroup/robotframework-bonjourlibrary) - Testing devices announcing services using the Bonjour/mDNS protocol. *No updates since 2019.*
- [Confluent Kafka Library](https://pypi.org/project/robotframework-confluentkafkalibrary/) - Wrapper for the confluent-kafka-python.
- [OKW Kafka](https://github.com/Hrabovszki1023/robotframework-okw-kafka) ([Keywords](https://hrabovszki1023.github.io/robotframework-okw-kafka/OkwKafkaLibrary.html)) - Keyword-driven Apache Kafka integration testing. Phase-based workflow (Start → Scope → Input → Produce → Consume → Verify → Stop), JSONPath field access, auto-typing, OKW token support ($IGNORE, $EMPTY), three match modes (EXACT, WCM, REGX), and memorize for cross-message correlation.
- [DHCP Client Library](https://github.com/Legrandgroup/robotframework-dhcpclientlibrary) - Library for testing DHCP servers. *No updates since 2019.*
- [DHCP Server Library](https://github.com/Legrandgroup/robotframework-dhcpserverlibrary) - Library for testing DHCP clients. *No updates since 2019.*
- [FTP Library](https://github.com/kowalpy/Robot-Framework-FTP-Library) - Library which makes it possible to test or use FTP server using Robot Framework keywords.
- [GraphQL Library](https://github.com/MobyNL/robotframework-graphqllibrary) ([Keywords](https://mobynl.github.io/robotframework-graphqllibrary/)) - Library for testing GraphQL APIs, with session management, query execution, response assertions and schema introspection.
- [HTTP Ctrl](https://pypi.org/project/robotframework-httpctrl/) - HTTP/HTTPS client and HTTP server services to make REST API testing easy.
- [HTTP Request (Java)](https://github.com/MarketSquare/robotframework-httprequestlibrary) - Library for HTTP level testing using Apache HTTP client.
- [HTTP Request (livetest)](https://github.com/peritus/robotframework-httplibrary) - Library for HTTP level testing using livetest tool internally. *No updates since 2021.*
- [HTTP Request (Requests)](https://github.com/MarketSquare/robotframework-requests) - Library for HTTP level testing using Request internally.
- [IMAP Library](https://github.com/rickypc/robotframework-imaplibrary) - Library to test IMAP email validation tasks. *No updates since 2021.*
- [MQTT Library](https://github.com/randomsync/robotframework-mqttlibrary) - Library that provides keywords for testing on MQTT brokers.
- [RabbitMQ](https://pypi.org/project/robotframework-rabbitmq/) - Work with RabbitMQ. *Archived; no updates since 2021.*
- [Requests Checker](https://pypi.org/project/robotframework-requestschecker/) - Check HTTP Response Status Codes. *Archived; no updates since 2019.*
- [Requests Logging](https://pypi.org/project/robotframework-requestslogger/) - Log HTTP requests and responses. *Archived; no updates since 2019.*
- [RESTinstance Library](https://pypi.org/project/RESTinstance/) - Robot Framework test library for (RESTful) JSON APIs.
- [Schemathesis](https://github.com/aaltat/robotframework-schemathesis) ([Keywords](https://aaltat.github.io/robotframework-schemathesis/SchemathesisLibrary.html)) - Property-based API testing by generating test cases from OpenAPI/GraphQL schemas.
- [SOAP Library](https://github.com/MarketSquare/Robot-Framework-SOAP-Library) ([Keywords](https://raw.githack.com/MarketSquare/Robot-Framework-SOAP-Library/master/Doc/SoapLibrary.html)) - Library for testing SOAP-based web services.
- [OKW API REST](https://pypi.org/project/robotframework-okw-api-rest/) - Keyword-driven REST API testing for OKW4Robot. Phase-based workflow (Start → Scope → Input → Action → Verify → Memorize → Stop), auto type detection, nested JSON via SetContext, file upload, OKW token support ($IGNORE, $EMPTY, $NULL), and three match modes (EXACT, WCM, REGX). ([Keyword Docs](https://hrabovszki1023.github.io/robotframework-okw-api-rest/OkwApiRestLibrary.html))
- [SSH Library](https://pypi.org/project/robotframework-sshlibrary/) - Test library for SSH and SFTP.
- [OKW Remote SSH](https://pypi.org/project/robotframework-okw-remote-ssh/) - Deterministic remote command execution and SFTP file transfer via SSH with structured verification (stdout, stderr, exit code, duration) and OKW contract matching. ([Keyword Docs](https://hrabovszki1023.github.io/robotframework-okw-remote-ssh/RemoteSshLibrary.html))
- [SNMP Library](https://pypi.org/project/robotframework-snmplibrary/) - Work with SNMP. *No updates since 2023.*
- [SSHTunnel Library](https://pypi.org/project/robotframework-sshtunnellibrary/) - Connect to remote host using SSH Local Forwarding. *No updates since 2020.*
- [Stub Library](https://pypi.org/project/robotframework-stublibrary/) - For all your HTTP needs. *No updates since 2019.*
- [Suds Library](https://github.com/ombre42/robotframework-sudslibrary) ([Keywords](http://ombre42.github.io/robotframework-sudslibrary/doc/SudsLibrary.html)) - Library for functional testing of SOAP-based web services with Suds, a dynamic SOAP 1.1 client. *No updates since 2018.*
- [UA RF TESTER](https://github.com/mikakaraila/UA-RF-TESTER) - OPC UA library for functional and security testing.
- [UPnP/SSDP Library](https://github.com/Legrandgroup/robotframework-upnplibrary) - Testing devices announcing services using the UPnP/SSDP protocol. *No updates since 2019.*
- [WebSocket Client](https://pypi.org/project/robotframework-websocketclient/) - Wrapper for the websocket-client module. *Archived; no updates since 2017.*
- [Wi-Fi Library](https://github.com/Legrandgroup/robotframework-wificlientcontroller) - Interact with wpa_supplicant and handle Wi-Fi events. *No updates since 2020.*
- [MailClientLibrary](https://github.com/noubar/RobotFramework-MailClientLibrary) - Send and receive emails over IMAP, SMTP and POP3.
- [TFTP Library](https://github.com/kowalpy/Robot-Framework-TFTP-Library) - TFTP client for Robot Framework.
- [Rammbock](https://github.com/MarketSquare/Rammbock) - Generic network protocol tester.
- [IBM MQ](https://github.com/nluwv/robotframework-ibmmq) - Thin wrapper around the ibmmq Python package.
- [JMS Library](https://github.com/MarketSquare/robotframework-jmslibrary) - Send and receive JMS messages via providers like ActiveMQ and WebLogic.

### Monitoring

- [PrometheusInterface](https://github.com/test-fullautomation/robotframework-prometheus) - Communicate with the monitoring system Prometheus.
- [RobotmkBridge](https://github.com/elabit/robotmk-bridge) - Bring results of arbitrary testing tools into Checkmk.

### Screenshots

- [Remotetransfer](https://pypi.org/project/robotframework-remotetransfer/) - Transfer screenshots from remoteserver to local machine. *Archived; no updates since 2019.*
- [Screencap Library](https://pypi.org/project/robotframework-screencaplibrary/) - Take screenshots and videos.
- [AutoRecorder](https://github.com/sebastianciupinski/robotframework-autorecorder) - Automatically record desktop video when a test or suite starts, based on ScreenCapLibrary.

### System and Network Management

- [Arista Library](https://github.com/aristanetworks/robotframework-aristalibrary) ([Keywords](http://aristanetworks.github.io/robotframework-aristalibrary/AristaLibrary.html)) - Interact with and configure Arista EOS network devices.
- [Docker](https://pypi.org/project/robotframework-docker/) - Work with Docker and Docker Compose.
- [IPMI](https://pypi.org/project/robotframework-ipmilibrary/) - Test IPMI devices.
- [MitmLibrary](https://github.com/MobyNL/robotframework-mitmlibrary) ([Keywords](https://mobynl.github.io/robotframework-mitmlibrary/)) - Intercept and manipulate network traffic with a mitmproxy-based proxy: stub or modify requests and responses, block or delay them, and assert on the traffic that passed through.
- [Ncclient](https://github.com/vkosuri/robotframework-ncclient) ([Keywords](https://vkosuri.github.io/robotframework-ncclient/)) - Robotframework NETCONF wrapper library of ncclient.
- [RoboNmap](https://github.com/abhaybhargav/RoboNmap) - Run Nmap port, service, OS, and vulnerability scans from Robot Framework tests.
- [Apache Tomcat](https://pypi.org/project/robotframework-apachetomcat/) - Manage Apache Tomcat server. *Archived; no updates since 2019.*
- [Zookeeper Manager](https://pypi.org/project/robotframework-zookeepermanager/) - Manage Apache Zookeeper. *Archived; no updates since 2020.*
- [Xvfb](https://pypi.org/project/robotframework-xvfb/) - Interact with Xvfb. *No updates since 2018.*
- [WinRegistry](https://pypi.org/project/winregistry/) - Work with Windows Registry.
- [PerfmonLibrary](https://github.com/damies13/robotframework-perfmon) - Read Windows Performance Monitor Counters. *No updates since 2023.*

### Testing And Debugging

- [Advanced Logging](https://pypi.org/project/robotframework-advancedlogging/) - Create additional logs. *Archived; no updates since 2019.*
- [Cache Library](https://github.com/Lakitna/robotframework-cache) - Cache values across test runs to speed up test suites.
- [DataDriver](https://github.com/Snooz82/robotframework-datadriver) - Data-driven testing from CSV, Excel, JSON and other external sources; generates test cases dynamically from a template.
- [Debug Library](https://github.com/imbus/robotframework-debuglibrary) - Interactive debugging for Robot Framework test suites.
- [Dependency Library](https://pypi.org/project/robotframework-dependencylibrary/) - Declare dependencies between Robot Framework tests.
- [Dependency Solver](https://pypi.org/project/robotframework-dependencysolver/) - A Robot Framework prerunmodifier for interdependent test cases execution.
- [Testrail](https://pypi.org/project/robotframework-testrail/) - Listener and pre-run modifier for working with TestRail. *Archived; no updates since 2019.*
- [RobotLiveTrace](https://github.com/iDentitY4/robotframework-live-trace) - Real-time GUI dashboard for visualizing test execution keyword call stacks and logs.
- [WebDialogs](https://github.com/Ymil/robotframework-webdialogs) - Browser-based dialogs and custom forms for human-in-the-loop Robot Framework executions.
- [Snapshot](https://github.com/timdegroot1996/robotframework-snapshot) - Compare text, JSON, XML and files against stored snapshots; fails with a diff on change.
- [TimeTravel](https://github.com/deekshith-poojary98/robotframework-timetravel) - Freeze, travel and advance the clock for deterministic testing of time-dependent scenarios such as token expiration and subscription renewals.
- [Curlify3](https://github.com/shpaker/curlify3) - Render requests sent with RequestsLibrary as ready-to-run curl commands, or log every request of a session to replay it from a terminal.
- [StatusChecker](https://github.com/robotframework/statuschecker) - Validate that executed test cases have the expected statuses and log messages.
- [AssertionEngine](https://github.com/MarketSquare/AssertionEngine) - Generic assertions for use inside libraries.
- [Mock](https://github.com/olesz/robotframework-mock) - Library for mocking keywords in unit tests.
- [RobotLibrary](https://github.com/datakurre/robotframework-robotlibrary) - Keywords for testing Robot Framework tasks.
- [robotframework-clang](https://github.com/maxrossello/robotframework-clang) - Library designed to execute and unit test C++ code interactively using Clang-REPL.


### Visual Testing

- [Applitools Robot Framework](https://github.com/applitools/eyes.sdk.python/tree/develop/eyes_robotframework) - Visual Verification Test Library using Applitools Eyes (Utilizes AppiumLibrary or\and SeleniumLibrary). *Archived; no updates since 2022.*
- [DocTestLibrary](https://github.com/manykarim/robotframework-doctestlibrary) - Simple Automated Visual Document Testing.
- [Eyes](https://pypi.org/project/robotframework-eyeslibrary/) - To automate visual software testing. *No updates since 2021.*
- [ImageHorizonLibrary](https://github.com/Eficode/robotframework-imagehorizonlibrary) ([Keywords](https://eficode.github.io/robotframework-imagehorizonlibrary/doc/ImageHorizonLibrary.html)) - Cross-platform, pure Python library for GUI automation based on image recognition.
- [WatchUI](https://github.com/Tesena-smart-testing/WatchUI) - Custom library for works with image, pdf and tesseract with RF.
- [Wopee_rf](https://docs.wopee.io/robot-framework/) - Visual regression testing library with AI-powered autonomous test maintenance and self-healing.
- [SikuliLibrary](https://github.com/MarketSquare/robotframework-SikuliLibrary) - UI testing through image recognition using Sikuli.

### Web Testing

- [AnywhereLibrary](https://github.com/luisxiaomai/robotframework-anywherelibrary) - Library for testing Single-Page Apps (SPA). Uses Selenium WebDriver and Appium internally. *No updates since 2022.*
- [Browser](https://pypi.org/project/robotframework-browser/) - Automate the browser using Playwright.
- [OKW Web Selenium](https://github.com/Hrabovszki1023/robotframework-okw-web-selenium) - Selenium WebDriver plugin for OKW4Robot. Widget-based web testing with automatic synchronization, YAML locators, and polling verification.
- [Page Object Library](https://github.com/boakley/robotframework-pageobjectlibrary) - Library that makes it possible to use the page object pattern when testing web pages.
- [Puppeteer Library](https://github.com/qahive/robotframework-puppeteer) ([Keywords](https://qahive.github.io/robotframework-puppeteer/PuppeteerLibrary.html)) - Web testing using Puppeteer internally.
- [QWeb](https://github.com/qentinelqi/qweb) - Keyword based test automation for the web. ([Keywords](https://qentinelqi.github.io/qweb/QWeb.html))
- [Selenium Library](https://github.com/robotframework/SeleniumLibrary) - Web testing based on Selenium.
- [Selenium Screenshots](https://pypi.org/project/robotframework-seleniumscreenshots/) - Capture annotated screenshots with SeleniumLibrary. *No updates since 2022.*
- [Selenium Testability](https://pypi.org/project/robotframework-seleniumtestability/) - Provides either manual or automatic waiting asyncronous events within SUT.
- [OpenAPI Tools](https://github.com/MarketSquare/robotframework-openapitools) - Libraries to test APIs that have an OpenAPI spec.
- [Roboswag](https://github.com/MarketSquare/roboswag) - Generate Python libraries from Swagger/OpenAPI specs.
- [Browser Extensions](https://github.com/MarketSquare/robotframework-browser-extensions) - Collection of extensions for the Browser library.
- [Browser Translation](https://github.com/MarketSquare/robotframework-browser-translation) - Finnish translation of the Browser library.
- [SeleniumLibrary Translation](https://github.com/MarketSquare/robotframework-seleniumlibrary-translation) - Translation of SeleniumLibrary keywords.
- [Vibium](https://github.com/Jhoan0714/robotframework-vibium) - Browser automation based on Vibium.

**[⬆ back to top](#contents)**

## Integrations and Examples

### Integrations

- [allure-robotframework](https://pypi.org/project/allure-robotframework/#data) - Robot Framework integration for Allure.
- [Renode](https://renode.readthedocs.io/en/latest/introduction/testing.html#) - Simulation in the loop testing for complex embedded systems based on Robot Framework.
- [robotframework-oxygen](https://github.com/eficode/robotframework-oxygen) - Convert the results of any testing tool or framework to RobotFramework's reporting.
- [robotframework-rp-tools](https://pypi.org/project/robotframework-rp-tools/) - Listener and visitor modules for integration with ReportPortal. *No updates since 2019.*
- [RobotMK](https://www.robotmk.org) - Integration for the Open Source monitoring solution [Checkmk](https://checkmk.com).
- [molecule-robotframework](https://pypi.org/project/molecule-robotframework/) - Ansible Molecule plugin for running molecule tests with Robot Framework.
- [pytest-robotframework](https://pypi.org/project/pytest_robotframework/) - Pytest plugin for creating Robot Framework reports and running tests.
- [Tesults](https://www.tesults.com/docs?doc=robot) - Listener that uploads Robot Framework results to the Tesults test reporting service. *Commercial.*
- [Xray](https://www.getxray.app/) - Jira test management app that imports Robot Framework results. *Commercial.*
- [n8n Nodes](https://github.com/MarketSquare/n8n-nodes-robotframework) - n8n community node that runs Robot Framework scripts in workflows.
- [Jira Xray Confluence](https://github.com/orenault/robotframework-jira-xray-confluence) - Library for Jira, Confluence and Xray (Cloud & Data Center).

### Network Testing

- [pyats.robot](https://pypi.org/project/pyats.robot/) - Sub-component of Cisco pyATS library for enabling network testing using Robot Framework.

### Remote Library Examples

- [robotframework-scala-remote-library](https://github.com/jg8481/robotframework-scala-remote-library) - Example of a Remote Server Keywords library implementation in Scala, based on a blog post by Thomas Jaspers.
- [Python Remote Server](https://github.com/robotframework/PythonRemoteServer) - Remote server implemented with Python.
- [Java Remote Server](https://github.com/robotframework/jrobotremoteserver) - Serve remote libraries implemented in Java.
- [JSON-RPC Remote](https://github.com/imbus/robotframework-jsonrpcremote) - Remote library implementation using JSON-RPC 2.0.
- [RPyC Remote](https://github.com/rlehfeld/robotframework-rpycremote) - Remote library implemented with RPyC.

### Custom Library Examples & Usage

- [Robotframework-custom-library-boilerplate](https://github.com/Dattebayooooo/RobotFramework-CustomLibrary-Boilerplate) - Example of writing custom keywords library implementation in python. *No updates since 2023.*
- [Obfuscation of python custom rf library](https://gist.github.com/Dattebayooooo/6974ae64dcb6933b992d8034cc340c87) - Steps to obfuscate.
- [How to use obfuscated library](https://gist.github.com/Dattebayooooo/abf3a83ada225e5fce2142fa88d211fb) - Loading Obfuscated library in Robotframework.
- [OKW Examples](https://github.com/Hrabovszki1023/okw-examples) - Runnable integration tests for the OKW library family: Web (Selenium), REST API, SSH, Kafka, and Docker environments — ready to clone and run.

**[⬆ back to top](#contents)**

## Tools

### Built-in Tools

- [Rebot](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#post-processing-outputs) - Generate logs and reports based on XML outputs and combine multiple outputs.
- [Libdoc](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#libdoc) - Generate keywords for test libraries and resource files.
- [Testdoc](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#testdoc) - Generate high-level HTML documentation from test cases.
- [Remote Interface](https://github.com/robotframework/RemoteInterface) - Introduction to the remote interface with a list of available remote servers.
- [Maven plugin](https://robotframework.org/MavenPlugin/) - Use Robot Framework from Maven.

### Advanced Testing Tools

- [Robot Framework Swarm](https://github.com/damies13/rfswarm) - Performance testing in Robot Framework.
- [Pabot](https://github.com/mkorpela/pabot) - Parallel executor for Robot Framework test cases.
- [RoboMachine](https://github.com/mkorpela/RoboMachine) - Model-based testing with Robot Framework. *No updates since 2022.*
- [RTS](https://github.com/slxiao/rts) - Regression test selection: picks only the Robot Framework suites affected by changed `.robot`/`.py` files instead of running everything.
- [JMeter Library](https://github.com/kowalpy/Robot-Framework-JMeter-Library) - Robot Framework and JMeter integration.
- [Robot Framework MBT](https://github.com/JFoederer/robotframeworkMBT) - Model-based testing with test case generation.
- [RobotframeworkNL](https://github.com/JFoederer/robotframeworkNL) - Move Robot Framework closer to natural language.

### Build Tools

- [Jenkins plugin](https://plugins.jenkins.io/robot/) - Collect and publish Robot Framework test results in Jenkins.
- [Ant task](https://github.com/lcarbonn/robotframework-ant) - Run Robot Framework tests from Ant. *No updates since 2015.*

### Toolkits

- [Robot Framework Solidity Testing Toolkit](https://github.com/jg8481/Robot-Framework-Solidity-Testing-Toolkit) - A toolkit for testing, deploying, and monitoring Solidity smart contracts on EVM-compatible blockchains using Robot Framework, with support for local clean-room environments and multichain setups.
- [PythonLibCore](https://github.com/robotframework/PythonLibCore) - Tools to ease creating larger test libraries for Robot Framework using Python.

### Enterprise Platforms

- [Salesforce Files Downloader](https://github.com/b-vamsipunnam/salesforce-files-downloader-tool) - Robot Framework-based tool using Pabot for parallel bulk download of Salesforce files and generation of Data Loader-compatible artifacts for migration, backup, and org refresh.
- [Salesforce Objects Scanner](https://github.com/b-vamsipunnam/salesforce-objects-scanner-tool) - Robot Framework-based tool integrated with Salesforce CLI to scan queryable sObjects and generate record counts for data volume analysis, LDV risk detection, and migration planning.

### Containerization

- [BrowserLibraryDocker](https://hub.docker.com/r/marketsquare/robotframework-browser/tags?page=1&ordering=last_updated) - Docker image for Robot Framework with BrowserLibrary.
- [docker-robot-framework](https://github.com/ppodgorsek/docker-robot-framework) - Robot Framework (with Firefox and Chrome) in Docker.
- [robotframework-distbot](https://github.com/rajeevnaikte/distbot) - Distribute tests across multiple machines or Docker containers. *No updates since 2022.*
- [Robot Framework Docker](https://github.com/ypasmk/robot-framework-docker) - Docker image to run Robot Framework tests.
- [n8n Robot Framework Docker](https://github.com/MarketSquare/n8n-robotframework-docker) - n8n with Robot Framework and Playwright, multi-arch images.

### Development and Editing Tools

- [RIDE - Robot Framework IDE](https://github.com/robotframework/RIDE/) - Lightweight and intuitive editor for Robot Framework test data.
- [RobotCode](https://robotcode.io/) - Tools, extensions, and plugins for working with Robot Framework.
- [RobotCode for VSCode](https://marketplace.visualstudio.com/items?itemName=d-biehl.robotcode) - VSCode extension.
- [RobotCode for Jetbrains](https://plugins.jetbrains.com/plugin/26216-robotcode--robot-framework-support) - Plugin for PyCharm/IntelliJ.
- [Robocop](https://robocop.dev/stable/) - Static code analysis tool and formatting with configurable rules.
- [Find Unused](https://github.com/Lakitna/robotframework-find-unused) - CLI tool to find unused keywords, arguments, returns, and global variables across folders.
- [RobotFramework Recorder](https://chromewebstore.google.com/detail/robotframework-recorder/jgimecbadohdchfdpajoegnbejfkndpg) - Chrome extension for recording Robot Framework steps for Selenium and Browser libraries.
- [robotframework-falsegreen](https://github.com/vinicq/robotframework-falsegreen) - Static scan that finds tests passing green without verifying anything (no oracle, swallowed failures, always-true checks), via the official robot.api.
- [robotframework-mind](https://github.com/ai94iq/robotframework-mind) - Exact lookups over Robot Framework test repos: tests by ticket or tag, keyword callers and variables, one line per hit. CLI and desktop app.
- [Notepad++ plugin](https://github.com/vkosuri/npp-robot) - Syntax highlighting for Robot Framework in Notepad++.
- [Robot Framework Hub](https://github.com/boakley/robotframework-hub) - Web app for browsing Robot Framework keyword libraries and resources. *No updates since 2021.*
- [RoboView](https://github.com/viadee/robotframework-roboview) - VS Code extension for managing keywords.

### Reporting Tools

- [robotframework-metrics](https://github.com/adiralashiva8/robotframework-metrics) - Dashboard view of execution results of a single run.
- [robotframework-dashboard](https://github.com/MarketSquare/robotframework-dashboard) - Dashboard for insights into test results across multiple runs.
- [DbBot](https://github.com/MarketSquare/DbBot) - Serialize Robot Framework test run results into a SQLite database. *No updates since 2019.*
- [robotframework-historic](https://github.com/adiralashiva8/robotframework-historic) - Generate historical reports from test results.
- [LibDocGen](https://pypi.org/project/robotframework-libdocgen/) - Documentation generator for Robot Framework libraries that creates clean, modern HTML/Markdown docs with global keyword search.
- [ReportLens](https://github.com/deekshith-poojary98/robotframework-reportlens) - An open-source tool that converts Robot Framework "output.xml" files into a modern, interactive, single-file HTML report for easier debugging and navigation of test execution results.
- [LibToc](https://github.com/amochin/robotframework-libtoc) - This tool generates docs using Robot Framework Libdoc for an entire folder (or multiple folders) with Robot Framework resources/libs and creates a TOC (table of contents) file for them.
- [Report Modifier](https://github.com/MarketSquare/robotframework-reportmodifier) - Filter report content by message, keyword name or path.
- [GHA Reports](https://github.com/rasjani/robotframework-ghareports) - Listener that generates reports for GitHub Actions.
- [TestDoc](https://github.com/MarvKler/robotframework-testdoc) - CLI tool to generate HTML test documentation.

### AI Tools

- [RobotFramework-AI](https://github.com/imbus/robotframework-ai) - Adds AI functionality (generates test data, replies to messages).
- [robotframework-test-assistant](https://github.com/jg8481/leon/tree/develop/packages/robotframework-test-assistant) - Conversational AI assistant for controlling Robot Framework test suites and RPA tasks. *No updates since 2023.*
- [Robot-Framework-AI-Agent-Datadriver](https://github.com/jg8481/Robot-Framework-AI-Agent-Datadriver) - AI agent project that combines the capabilities of Codename Goose, MCP tools, the Robot Framework ecosystem, decentralized LLMs on Ollama, and Docker.
- [Result Companion](https://github.com/miltroj/result-companion) - AI-powered Robot Framework debugger — pinpoints why tests failed and how to fix them directly in log.html; supports custom analysis prompts and 100+ LLM providers.
- [robotframework-agentskills](https://github.com/manykarim/robotframework-agentskills) - Modular skills and agents for AI coding assistants (Claude Code, Copilot, Cursor, etc.) to write, debug, and migrate Robot Framework tests, with an MCP server and multi-agent installer.
- [rf-mcp](https://github.com/manykarim/rf-mcp) - Robot Framework MCP Server, exposing keyword execution, library docs, and test runs to MCP-compatible AI assistants.
- [robotframework-selfhealing-agents](https://github.com/MarketSquare/robotframework-selfhealing-agents) - Automatically repairs failing Robot Framework tests using AI agents.
- [Natural-Language-to-Robot-Framework](https://github.com/monkscode/Natural-Language-to-Robot-Framework) - Generates Robot Framework test files from plain English descriptions using AI.
- [Robot Framework MCP](https://github.com/sourcefuse/robotframework-mcp) - MCP server with SeleniumLibrary and Browser backends.
- [Heal](https://github.com/manykarim/robotframework-heal) - Listener for library-agnostic self-healing of tests.
- [Prompt Forge](https://github.com/MarketSquare/rf-prompt-forge) - Prompt templates for LLMs working with Robot Framework.
- [Robot Framework Plugins](https://github.com/MarketSquare/robotframework-plugins) - Skills, subagents and hooks for coding agents.
- [Harness](https://github.com/manykarim/robotframework-harness) - Agent skill, hooks and live RobotCode session.
- [AI Agent](https://github.com/d-biehl/robotframework-aiagent) - Library for working with AI agents.

### Execution Tools

- [robotframework-executor](https://github.com/MandyYdnam/Robo_App) - GUI application for running Robot Framework tests with features like parallel execution, batch monitoring, and historical stats. *No updates since 2021.*
- [robotframework-webservice](https://github.com/MarketSquare/robotframework-webservice) - Webservice for running Robot Framework test cases.
- [robotframework-aio](https://robotframework-aio.org/) - RobotFramework AIO (All In One) installer for both Windows and Linux.
- [RetryFailed](https://github.com/MarketSquare/robotframework-retryfailed) - Listener that retries tests or tasks based on tags.
- [Listeners Collection](https://github.com/MarketSquare/RobotFrameWorkListeners) - Curated collection of practical listeners.
- [Medusa](https://github.com/insys-icom/medusa) - Run test suites in parallel.

### (Interactive) Learning Tools

- [Robot Framework Online Playground](https://robotframework.org/code/) - Try tutorial examples in the browser or share code on forums or Slack.
- [Code Examples](https://github.com/Snooz82/robotframework-code-examples) - Various file configurations for Robot Framework.
- [robotkernel](https://github.com/robots-from-jupyter/robotkernel) - Robot Framework kernel for Jupyter notebooks.
- [xeus-robot](https://github.com/jupyter-xeus/xeus-robot) - Jupyter kernel for Robot Framework based on the xeus protocol. *No updates since 2023.*

**[⬆ back to top](#contents)**

## Resources

- [robotframework-cookbook](https://github.com/adrianyorke/robotframework-cookbook) - A curated list of delicious Robot Framework recipes that will help accelerate the development of test automation scripts, especially for beginner or intermediate level engineers.
- [RobotFramework YouTube Channel](https://www.youtube.com/c/RobotFrameworkChannel) - with speaches from previous Robocon and [tutorials in the live section](https://www.youtube.com/@RobotFrameworkChannel/streams).
- [Pekka's Demos](https://www.youtube.com/playlist?list=PLSK6YK5OGX1BHhuGsz407aPuxPUILmzOP) - A playlist of video's demonstrating Robot Framework by its creator Pekka.

### Robocon

- [Official Robot Framework Conference](https://www.robocon.io/)

- [CFP 2027](https://pretalx.com/robocon-2027/cfp) - Call for Proposals open until October 4, 2026.
- [Videos 2026 - see YouTube channel](https://www.youtube.com/@RobotFrameworkChannel) - (no playlist yet).
- [Playlist 2025](https://www.youtube.com/playlist?list=PLSK6YK5OGX1A1rYDyB-2bVgJcXAwhe62G)
- [Playlist 2024](https://www.youtube.com/playlist?list=PLSK6YK5OGX1CECNLS7E9H2iTsWPMZrHmA)
- [Playlist 2023](https://www.youtube.com/playlist?list=PLSK6YK5OGX1DYqe35OX0_CqE1DEP7dI9I)
- [Playlist 2022](https://www.youtube.com/playlist?list=PLSK6YK5OGX1AN9PSVHz1vsoSqbz3tFS_C)
- [Playlist 2021](https://www.youtube.com/playlist?list=PLSK6YK5OGX1ALlSRlwr9dWJu3mFHMlVq8)
- [Playlist 2020](https://www.youtube.com/playlist?list=PLSK6YK5OGX1AZMAffD8EiTDq0lfzshRNg)
- [Playlist 2019](https://www.youtube.com/playlist?list=PLSK6YK5OGX1D-QpVap5C7NlfurQ1dsGbt)
- [Playlist 2018](https://www.youtube.com/playlist?list=PLSK6YK5OGX1AUdykW4DYwNeSN_6qDE_-z)

### Wrobocon

- [Robot Framework Conference by Polish Community](https://wrobocon.eu)

- [Conference 2024](https://www.youtube.com/watch?v=KQlBYqSI2V4)
- [Conference 2023](https://www.youtube.com/watch?v=VHysJ8hbUPI)
- [Conference 2022](https://www.youtube.com/watch?v=1me0OXmgLSg)

### Theses

- [Data-Driven and Keyword-Driven Test Automation Frameworks](http://eliga.fi/Thesis-Pekka-Laukkanen.pdf) - Master's Thesis, Pekka Laukkanen (2006).
- [Web Application Test Automation with Robot Framework](https://www.theseus.fi/bitstream/handle/10024/93164/Thesis_Jani_Luostarinen_v1_0.pdf?sequence=1) - Bachelor's Thesis, Jani Luostarinen (2015).
- [RF performance testing using Robot Framework](https://www.theseus.fi/bitstream/handle/10024/118485/Ollanketo_Joni.pdf) - Joni Ollanketo (2016).
- [Enabling Self-healing Locators for Robot Framework with Large Language Models](https://helda.helsinki.fi/items/8cdf6a7e-bcfa-45bb-a0ed-caae6b20df4d) - Master's thesis, Paavo Rohamo (2024).

**[⬆ back to top](#contents)**

## Trainings

- [RFCP Training Providers](https://cert.robotframework.org/providers) - Official page of the RFCP accredited training providers.

**[⬆ back to top](#contents)**
