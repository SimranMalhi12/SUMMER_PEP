

Question - User class that validates a password, hashes it saves to Db sends a welcome email.
Task: List the actors, then split into responsiblilites

class User{
useremail, password,
    Class UserPassword extends User{
    password.validate();
}
class Hash extends User{
    if(password.validate()){
    bcrypt.hash(password)
}

    }
    Class UserDb{
        mYSql.save(password)
    }
    class UserWelcome{
        print(:Welcome);
    }

}

SRP -Single Responsibilty 
1---spot the actors (warm-up),A report has fetchData(), calculateTotals(), renderHtml() and emailToBoss(). List every actor who could request a change then group the methods/(Looking for 4 reasons-> split into data source ,calculation presentationn delivery)

2-- justify or merge. A student splits User into User ,UserValidtaion ,and UserNameFormatter .Is UserNameFormatter a real separate responsiblity or over -splitting ?Defend with a "reason to change".Looking for: judgment -if formatting only ever changes alongside display it may belong with presentation not it own class.

3---Refractor .Given a FileParser that reads a file from disk,parses CSV rows validates them and wries  results to a database --redraw it as separate classes and name each one's single reason to change.

solutions
1.class Report{
  int data ;

}
classs ReportData{
     void reportdata()
}
class calculateTotal[
   calucateTotal(){
      total+total
   }
]
class SendEmail{
  smtp(sendMail , +'html')
}

2. Usernameformatter is separate responsibility or over-splitting totaly depends on the use case and type of inputs from the user,
 although in most cases it is over spliting and can be contained inside userValidator.

3. class Refractor{
    file Filename;
}
  class ReadFile extends Refractor{
      bytes read(super.filename){
         
      }
  }
  class Parsing extends Readfile{
      parsedData = parseCsv(fileRead)
  }
  Class Validates extends Parsing{
      validatedData = validate(parsedData);
  }
  Class writeToDb{
     sql(validatedData , 'sqldb');
  }



OCP -OPEN /CLOSED
Kill the switch . A shipppingCalculator has if country == "US" ...elif "UK"...elif "IN"....Refractor so adding a new country means a file ,not editing the calculator .

Extend a discount engine .An Order.applyDiscount() hardcodes seasonal ,loyalty ,and coupn logic in one method .Design an extension point so markting can add a "referral discount" without touching order.


1..
interface ShippingStrategy {
    double calculateShipping();
}
class USShipping implements ShippingStrategy {
    public double calculateShipping() {
        return 10;
    }
}

class UKShipping implements ShippingStrategy {
    public double calculateShipping() {
        return 15;
    }
}

class IndiaShipping implements ShippingStrategy {
    public double calculateShipping() {
        return 5;
    }
}
ShippingStrategy shipping = new IndiaShipping();
shipping.calculateShipping();
# new country 
class CanadaShipping implements ShippingStrategy {
    public double calculateShipping() {
        return 12;
    }
}

# just create  a interface in which create diffrent classes for each functionality because it will not change the class  but if we add the new function in same class then it voilates the rule of ocp principle as we cann't modify the existing code So in order to add a new country we create a new class for every new country .

Interface Format{
    export (image:string):void;
}
class PNGExporter implements  Format{
    export (image:string):void{
        console.log( `Exporting ${png} as PNG` )
    }

}
class JPGExporter implements Format{
    export (image:string):void{
        console.log(`Exporting ${jpg} as JPG`)
    }
    
}



const png = new PNGExporter();
const jpg = new JPGExporter();

const imageExporter = new ImageExporter(png);
imageExporter.export('image1');

const imageExporter2 = new ImageExporter(jpg);
imageExporter2.export('image2);


1. OPEN/CLOSED   -- 
interface MessageChannel {
    void send(Message message);
}
class EmailChannel implements MessageChannel {
    public void send(Message message) {
        System.out.println("Sending Email");
    }
}

class SMSChannel implements MessageChannel {
    public void send(Message message) {
        System.out.println("Sending SMS");
    }
}

class SlackChannel implements MessageChannel {
    public void send(Message message) {
        System.out.println("Sending Slack message");
    }
}

2.DIP -   // service must be unit -testable
class NotificationService {

    private MessageChannel channel;

    NotificationService(MessageChannel channel) {
        this.channel = channel;
    }

    void notify(Message message) {
        channel.send(message);
    }
}
class FakeChannel implements MessageChannel {

    public void send(Message message) {
        System.out.println("Fake send");
    }
}

3.  ISP --- channel can't handle fake/unwanted message type
interface Channel {
   sendText();
   sendImg();
   sendVdo();
    
}
class textchannel implements Channel{
   void SendText();
}

class SendImg implements Channel {
    void Sendimg();
}
class SendVdo implements Channel{
    void sendVdo();
}


ques- design a login system that today uses email+passowrd but must later support Google Oauth and magic links -without changing the code that checks "is that user logged in" Keep the interface each provider implements miminal :

interface LoginnUser(){
    boolean login();

}

class authlogin implements LoginUser  {
    
}
class GoogleOauth implements LoginUser{

}
class MagicLinks implements LoginUser{

}



