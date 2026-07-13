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