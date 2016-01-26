_Version1.1_

![](http://asmarterplanet.com/mobile-enterprise/files/mobile-application-project-management.png)

#Summary 
Hastanın şikayetlerine göre, hastayı doğru birime yönlendiren ve istediği doktordan randevu almasını sağlayan bir sistemdir. Hastanın verdiği bilgiler ve şikayetler üzerine belirlenen ön tanılar, hastanın seçtiği doktora yardımcı olması için bildirilir.


#Background 
The aim of this document is explaining the requirements of ‘CMPE Social       Life’ with glossary part, detailed explanations of requirements and references   part.  There are two parts of ‘Requirements’ section; ‘Functional Requirements’   and ‘Non-Functional Requirements’.
 
Glossary part consists of keywords that are used very much in ‘Requirements’ part and their explanations.  This section is totally for giving prior knowledge about our project.

Requierements part is divided two main parts. The part of ‘Functional requirements’ covers behavior of system and services the system provides. Basically, there will be topics includes applications  features for users. There are four subtopics in this part: User Requirements, Event Requirements, Group Requirements and System Requirements. The part of ‘Non-Functional requirements’ consists of information about system properties, constraints and process requirements. In other words, this part will be technical perspective of the project requirements.   

![](http://agafonovslava.com/image.axd?picture=%2F2013%2F11%2Frequirements.jpg)

#Requirements 

##1. Functional Requirements 
  * **1.1 User Requirements**
    * **1.1.1 Patient**
      * _**1.1.1.1 Registered**_
        * Members should be able to login to the system via their registered e-mail address and the password.
        * Members shall have a profile page which includes information, his/her medical history, appointments etc.
        * Members can benefit from every functionality of the system including forming an appointment.
        * Members should be able to reset their password by an e-mail from the system when they forget their password.
        * Members should be able to edit their profiles.
      * _**1.1.1.2 Non-Registered**_
        * Guests shall be able to register to the system by filling the registration form.
        * Guests can benefit from every functionality of the system except forming an appointment.
        * To arrange an appointment guests have to register to the system.
    * **1.1.2 Doctor**
      * Doctors should be able to login to the system via their registered e-mail address and the password.
      * Doctors shall have a profile page which includes information, his/her specialities, education, experiences etc.
      * Doctors should be able to reset their password by an e-mail from the system when they forget their password.
      * Doctors should be able to edit their profiles.
      * Doctors should be able to view a table about appointments including:
        * Patients’ profiles whom formed an appointment from him/her, except the Date and the time of the appointment.
        * Pre-diagnosis of the patient which was created by the system. 
        * previous appointments from other doctors.
  * **1.2 Pre-Diagnosis Requirements**
    * !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    * Başka bi siteden aldığımız symptom checker ı bu aşamada kullanacağız
    * Bundan elde ettiğimiz verilerden hastaya hangi bölüme gidiceğini söyleceğiz.
    * Hasta öntanıları görmeyecek, sadece gideceği bölümü görecek.
    * Öntanılar şikayetlerle birlikte doktora gösterilecek
    * !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  * **1.3 Appointment Requirements**
    * _**1.3.1 Patient**_
      * Patient should have completed the pre-diagnosis application.
      * Patient should be a registered user.
      * Non-registered patients should be directed to registration page.
      * Patients should be able to choose among possible departments that are resulted from pre-diagnosis system.
      * Patients should be able to choose among listed doctors .
      * Patients should be able to arrange an appointment from the calendar among available dates of the doctor.
    * _**1.3.2 Doctor**_
      * Doctor should be informed when an appoinment is arranged.
      * Doctor should be able to inspect patients info from updated appointment table.
      * Doctor should be able to change its available dates in the calendar.
    * _**1.3.3 Hospital**_
      * Available dates and time of the doctors must be provided by the hospial.
  * **1.4 Post-Appointment requirements**
    * Doctor must enter the final diagnosis of the patient.
    * Final diagnosis of the patient will be added to medical history of the patient.
    * System resulted medical history will be used to improve pre-diagnosis system.


##2. Non-Functional Requirements 

   * _**2.1 Security and Reliability**_
    * 2.1.1 There should be a system for protecting private informations, database, encrypted informations from unwanted people.
    * 2.1.2 All the records and database shall be copied monthly for possible failures.
   * _**2.2 Usability**_
    * 2.2.1 The application should have a helpful, understandable and not complicated user interface so that everyone can easliy use it.
    * 2.2.2 The language of the application should be plain so that there will no any confusion.
    * 2.2.3 Usability shall be tested with several user groups by user tests. 
    * 2.2.4 In the web page, member should be able to see what he or she wants to see in 3 clicks.
   * _**2.3 Server Capacity**_
    * 2.3.1 All the user should be able to use application simultaneously.
    * 2.3.2 The system should be able to used by 1000 users simultaneously.
   * _**2.4 Efficiency**_  
    * 2.4.1 The user shall be responsed in maximum 2 seconds.
   * _**2.5 Availability**_
    * 2.5.1 The system should be implemented as both Android application and web application
    * 2.5.2 The system shall run everytime except the maintenance periods.
    * 2.5.3 The android application shall also be available for mobile devices.
    * 2.5.4 When the system crushes down, it should be available in one day.


![](http://www.zeiss.com/content/microscopy/international/website/en_de/desktop/service-support/glossary/jcr%3Acontent/stagepar/stage/slide/stageimage/image.img.jpg/1391094697983.jpg/glossary-stage.jpg)
#Glossary

 * **Member:** A person who can create account and enter the system as a user.

 * **Guest:** A person who can temporarily enter website and see limited things according to policies.

 * **Admin:** A person who responsible for managing   a computer or network , updating security settings, providing valuable help about  the problem etc. . Also, that person  has full access to the system because of  his/her responsibilties.

 * **Profile:** A brief written description that provides information about that user. Also, some photos and sharings may include in profile.

 * **Account:** An account is a collection of information that tells the system which information you can access, what changes you can make to the system, and your personal preferences, such as your profile page and sharings.

 * **Password:** A secret series of characters that enables a user to access his/her own account. The password helps ensure that unauthorized users do not access the that account. In addition, data files and programs may require a password.

 * **Username(email):** A unique sequence of characters used to identify a user and allow access to a his/her own  account.

 * **Database:** A database is an organized collection of data. The data is typically organized to model aspects of reality in a way that supports processes requiring information.

 * **Encryption:** Encryption is the process of encoding messages or information in such a way that only authorized parties can read it.

 * **Interface:** The visual part of website or application where user can interact with application.  

 * **Creator:** The creator of a group is the member who creates the group. The creator is the only member who can set/change the privacy options of a group and delete a group.

 * **Moderator:** A member of a group who is responsible of moderating the group by accepting new members, banning ill-behaving members etc.

 * **Group member:** A group member is a member who has joined a group and can share content on the group page.

 * **Event:** Something that occurs in a certain place during a particular interval of time.

 * **Group:** A number of persons or things ranged or considered together as being related in some way.
***