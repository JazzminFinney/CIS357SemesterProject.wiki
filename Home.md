# Using Swift UI to Create an App

## Overview
## Getting Started

## Step-By-Step Instructions
To begin this project we created a Swift app by opening Xcode, selecting "Create new project" and then selecting "App" On the next screen, select the dropdown menu and selecting "SwiftUI" 
<img width="486" alt="Screen Shot 2022-12-09 at 5 55 48 PM" src="https://user-images.githubusercontent.com/114160320/206808693-3dcc9d57-6cc5-4f88-9434-e357370a44fc.png">
### Getting started with the Swift application
To stay organized, delete both test folders and their contents. 
Then add two folders, "Model" and "Views"
Move the ContentView file into the Views folder. This is the initial UI for the application and where a large chunk of our code goes. 
### We're going to start by adding our different Views. 
With the Views folder selected, click File > New > SwiftUI View. Name your view "EditProfileView".

Next, Add the WarGameView. Select the Views folder, click File > New > SwiftUI View. Name your view "WarGameView"

Next, Add the SlotsGameView. Select the Views folder, click File > New > SwiftUI View. Name your view "SlotsGameView"

Next, Add the LeaderboardView. Select the Views folder, click File > New > SwiftUI View. Name your view "LeaderboardView"

Next, Add the WarModalView. Select the Views folder, click File > New > SwiftUI View. Name your view "WarModalView"

Next, Add the SlotsModalView. Select the Views folder, click File > New > SwiftUI View. Name your view "SlotsModalView"

### Your Folder Tree Should Now Look Like This: 
<img width="259" alt="Screen Shot 2022-12-09 at 6 42 46 PM" src="https://user-images.githubusercontent.com/114160320/206812746-5c9caa5d-d12d-45c0-92bd-fa84980d26ce.png">




### Now we are going to add our images for this application in the Assets folder. 
Click you assets folder, and add three folders inside. One named "SlotsGameAssets", "WarGameAssets", and "Avatar Icons" This is how we populated images for the slots machine and card game.
You can find images of slots icons online, for example, these are the images we used for our three fruits inside the SlotsGameAssets folder :
<br/>
<img width="69" alt="Screen Shot 2022-12-09 at 6 50 43 PM" src="https://user-images.githubusercontent.com/114160320/206813320-e7161612-f6da-449d-9849-a358093672ca.png">
<img width="72" alt="Screen Shot 2022-12-09 at 6 50 53 PM" src="https://user-images.githubusercontent.com/114160320/206813331-556e0086-f5ec-4ad9-abbf-e3f5b438abc1.png">
<img width="88" alt="Screen Shot 2022-12-09 at 6 51 03 PM" src="https://user-images.githubusercontent.com/114160320/206813348-a2b93d49-7e30-4f6d-b6d4-3b72ab41441a.png">
### You can find images for the Avatar Icons folder online. For example, we used some of these:
<img width="95" alt="Screen Shot 2022-12-09 at 6 55 14 PM" src="https://user-images.githubusercontent.com/114160320/206813658-f1c7d0f6-baf8-4512-8a1f-cc2b3e6260ef.png">
<img width="110" alt="Screen Shot 2022-12-09 at 6 55 22 PM" src="https://user-images.githubusercontent.com/114160320/206813667-a226459d-71c6-45c7-af10-ff85656139cb.png">

### You can find images for the WarGameFolder online as well. You need a 2 of clubs, 3 of diamonds, 4 of spades, 5 of hearts, 6 of diamonds, 7 of clubs, 8 of hearts, 9 of spades, 10 of diamonds, and a Jack, Queen, King, and Ace.  These cards will be used to depict whether or not a player won in a round. 

### Now, two color sets in your asset folder. 
One named P1 and one named Color. These color sets can be created by json folders.

**Lastly, you need a background image for the WarGameAssets Folder Save this image and add it to your WarGameFolder named background.png**
![background](https://user-images.githubusercontent.com/114160320/206814003-122c8b91-c992-4cc4-80de-7c1c00319f13.jpg)




Lastly, for the Assets, add an icon image for a chest, and an icon image for Poker.
### Now we're going to go to our EditProfileView and populate the code for users to edit their profile. 

### Time to edit the EditProfileView view. But first add a file to the Models folder.
Click Models, Select File > New > SwiftFile and name it "EditProfileModel"
Delete pre-populated code and use this:


`import Combine`

`final class test:ObservableObject {`
    `@Published var var1:String = ""`
    `@Published var var2:String = ""`
`}`

### Now navigate to the EditProfileView in the Views folder. 
Delete all contents in the code and add the following:

import SwiftUI

struct EditProfileView: View {
    
    //make a default profile pic
    @Binding var selectedPfp: String
    @Binding var nickNameField: String
    @Binding var statusField: String
    @Binding var bioField: String
    
    let gradient1 = Gradient(colors: [Color(.white), Color("P1")])
    
    var body: some View {
        
        ZStack{

            VStack{
                
                Image(selectedPfp)
                    .resizable()
                    .aspectRatio(contentMode: .fill)
                    .frame(width: 180, height: 180)
                    .clipShape(Circle())
                    .clipped()
                    .padding()
                
                Text("Choose an avatar: ")
                
                Picker(
                    selection: $selectedPfp,
                    label: Text("Profile Character"),
                    content: {
                        Text("Bear").tag("bear")
                        Text("Cat").tag("cat")
                        Text("Chicken").tag("chicken")
                        Text("Dog").tag("dog")
                        Text("Dog (Intimidating)").tag("dog2")
                        Text("Panda").tag("panda")
                        Text("Rabbit").tag("rabbit")
                        Text("Weasel").tag("weasel")
                        Text("Puffer Fish").tag("puffer-fish")
                        Text("Snake").tag("snake")
                        //Text("Deafult").tag("user1")
                    }).padding(.bottom, 10.0)
                
                Spacer()
                VStack{
                    Text("Name:").padding(.trailing, 279.0)
                    TextField("Enter", text: $nickNameField)
                        .textFieldStyle(RoundedBorderTextFieldStyle())
                    
                } .padding(.trailing, 16.0)
                    .padding(.leading, 16.0)
                
                VStack{
                    Text("Status:").padding(.trailing, 275.0)
                    TextField("Enter", text: $statusField)
                        .textFieldStyle(RoundedBorderTextFieldStyle())
                    
                } .padding(.trailing, 16.0)
                    .padding(.leading, 16.0)
                
                VStack{
                    Text("Bio:").padding(.trailing, 300.0)
                    TextField("Enter", text: $bioField)
                        .textFieldStyle(RoundedBorderTextFieldStyle())
                    
                } .padding(.trailing, 16.0)
                    .padding(.leading, 16.0)
                    .padding(.bottom, 50.0)
                Spacer()
                
                Image("poker2")
                    .resizable()
                    .aspectRatio(contentMode: .fill)
                    .frame(width: 90, height: 90)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                
            }
        }.padding()
            .background(LinearGradient(gradient: gradient1, startPoint: .top, endPoint: .bottom))
            
    }
    
}

`struct EditProfileView_Previews: PreviewProvider {`
    `static var previews: some View {`
        `EditProfileView(`
            `selectedPfp: .constant("user"),`
            `nickNameField: .constant(""),`
            `statusField: .constant(""),`
            `bioField: .constant(""))`
    `}`
`}`




the above code organizes the profile view into a Vertical stack inside a ZStack. The Binding functionality of SwiftUI allows users to pass these values across the screen, in this case, profile photo, bio, status, and name are all passed from the EditProfileView to the MainContent view through their binding. You see in the last section struct EditProfileView_Previews: the EditProfileView contains those values to be passed. 
### Now navigate to your ContentView main view inside your Views folder.
delete the code and replace with the following:

import SwiftUI

struct ContentView: View {
    let gradient = Gradient(colors: [.red, .purple])
    @State private var selectedPfp: String = "user1"
    @State private var nickNameField: String = "player"
    @State private var statusField: String = ""
    @State private var bioField: String = ""
    @State private var playerToken: Int = 0
    
    var body: some View {
        NavigationView{
            ZStack{
                VStack {
                    HStack {
                        Spacer()
                        Image(selectedPfp)
                            .resizable()
                            .aspectRatio(contentMode: .fill)
                            .frame(width: 180, height: 180)
                            .clipShape(Circle())
                            .clipped()
                            .padding()
                            .shadow(color: Color.black.opacity(0.25),
                                    radius: 10, x:0, y:10)
                        Spacer()
                    }
                    
                    Text("Let's go another round, ").font(.system(size:24).bold())
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                       // .padding()
                        .foregroundColor(.white)
                    Text(nickNameField + "!").font(.system(size:35).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 5.0)
                    Text("Today I'm feeling: " + statusField).font(.system(size:16).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                    Spacer()
                    HStack{
                        Image("chest")
                            .resizable()
                            .aspectRatio(contentMode: .fill)
                            .frame(width: 170, height: 170)
                            .shadow(color: Color.black.opacity(0.2),
                                    radius: 10, x:0, y:5)
                        VStack{
                            Text("Current Tokens: ").font(.system(size:20))
                                .foregroundColor(.white)
                                .shadow(color: Color.black.opacity(0.3),
                                        radius: 10, x:0, y:5)
                            Text(String(playerToken)).font(.system(size:32).bold()).fontWeight(.heavy).foregroundColor(Color(hue: 0.126, saturation: 0.741, brightness: 0.974))
                                .shadow(color: Color.black.opacity(0.25),
                                        radius: 10, x:0, y:0)
                        }
                    }
                    .padding(.bottom)
                    Spacer()

                    HStack{
                        Spacer()
                        NavigationLink(destination: SlotsGameView(playerToken: $playerToken)){
                            Text("Slot Mania")
                                .font(.system(size:20))
                                .foregroundColor(.white)
                                .bold()
                                .padding()
                                .padding(.horizontal)
                                .background(Color(red: 0.892, green: 0.309, blue: 0.477))
                                .cornerRadius(120)
                                .shadow(color: Color.black.opacity(0.25),
                                        radius: 10, x:0, y:8)
                        }
                        Spacer()
                        NavigationLink(destination: WarGameView(playerToken: $playerToken)){
                            Text("War Game")
                                .font(.system(size:20))
                                .foregroundColor(.white)
                                .bold()
                                .padding()
                                .padding(.horizontal)
                                .background(Color(red: 0.892, green: 0.309, blue: 0.477))
                                .cornerRadius(120)
                                .shadow(color: Color.black.opacity(0.25),
                                        radius: 10, x:0, y:8)
                                
                        }
                        Spacer()
                    }
                    .navigationTitle("")
                    .navigationBarTitleDisplayMode(.inline)
                    //.navigationBarHidden(true)
                    .navigationBarItems(
                        leading:
                            NavigationLink(
                                destination: LeaderboardView(),
                                label: {
                                    Image(systemName: "flag.filled.and.flag.crossed")
                                        .foregroundColor(.white)
                                        .font(.title)
                                        .shadow(color: Color.black.opacity(0.2),
                                                radius: 10, x:0, y:5)
                                }),
                        trailing:
                            NavigationLink(
                                destination: EditProfileView(selectedPfp: $selectedPfp, nickNameField: $nickNameField,
                                    statusField:
                                    $statusField,
                                    bioField:
                                    $bioField),
                                label: {
                                    Image(systemName: "person")
                                        .foregroundColor(.white)
                                        .font(.title)
                                        .shadow(color: Color.black.opacity(0.3),
                                                radius: 10, x:0, y:5)
                                })
                    )
                }
                .padding()
                .background(LinearGradient(gradient: gradient, startPoint: .top, endPoint: .bottom))
                
            }
        }.accentColor(.black)
    }
}
struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
    }
}










## Conclusion

## See Also
* [Swift UI Tutorials by Apple](https://developer.apple.com/tutorials/swiftui)
* [Firebase Quickstart](https://firebase.google.com/docs/firestore/quickstart)