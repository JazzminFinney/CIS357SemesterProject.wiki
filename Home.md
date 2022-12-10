# Using Swift UI to Create an App

## Overview
For our project, we focused on learning SwiftUI. Specifically, we created a Game Lobby App using SwiftUI and within this app, we showcase a user profile page, two common games, instructions for those games, and a leaderboard containing populated data.

Within this tutorial, you will be able to follow along to create a Game Lobby App. The user will have the option to choose from two games. Each game has a set of instructions and they are able to earn as many tokens as they would like. The user will also have the option to customize their "player profile" where they can set a status, provide a bio description, and choose an avatar to represent them while playing. Lastly, a leaderboard will be available for viewing by all players but this currently will just contain mock data unless you are connected to a firebase. (The firebase portion will not be shown in this tutorial). 

## Getting Started
The Game Lobby app was built using Xcode version 14.1 and our project was always run on an iPhone 14 Pro. If you have worked with Swift in the past, you will notice in the step-by-step instructions below that you will be selecting “SwiftUI” instead of “Storyboard” when creating your new Xcode project. It is important to note that your Mac should be running macOS Monterey or later in order to preview and interact with views from the canvas in Xcode. 

## Step-By-Step Instructions
To begin this project we created a Swift app by opening Xcode, selecting "Create new project" and then selecting "App". On the next screen, select the dropdown menu under interface and select "SwiftUI". 

<img width="451" alt="image" src="https://user-images.githubusercontent.com/90477934/206826814-308a874b-5586-4d66-9cc1-df0142d293ca.png">

### Organize the Project in Folders
To stay organized, delete both test folders and their contents. 
Then add two folders, "Models" and "Views"
Move the ContentView file into the Views folder. This is the initial UI for the application and where a large chunk of our code goes. 

### Add SwiftUI Views into the Views Folder
With the Views folder selected, click File > New > SwiftUI View. Name your view "EditProfileView".

Next, Add the WarGameView. Select the Views folder, click File > New > SwiftUI View. Name your view "WarGameView"

Next, Add the SlotsGameView. Select the Views folder, click File > New > SwiftUI View. Name your view "SlotsGameView".

Next, Add the LeaderboardView. Select the Views folder, click File > New > SwiftUI View. Name your view "LeaderboardView".

Next, Add the WarModalView. Select the Views folder, click File > New > SwiftUI View. Name your view "WarModalView".

Next, Add the SlotsModalView. Select the Views folder, click File > New > SwiftUI View. Name your view "SlotsModalView".

### Check Your Folder Tree
Your project folders should look like the following image below.

<img width="259" alt="Screen Shot 2022-12-09 at 6 42 46 PM" src="https://user-images.githubusercontent.com/114160320/206812746-5c9caa5d-d12d-45c0-92bd-fa84980d26ce.png">

### Add Images to the Assets Folder 
Click your assets folder, and add three folders inside. They should be named "SlotsGameAssets", "WarGameAssets", and "Avatar Icons". This is how we populated images for the slot machine and the card game known as war.
You can find images of slots icons online, for example, these are the images we used for our three icons inside the SlotsGameAssets folder:
<br/>
<img width="69" alt="Screen Shot 2022-12-09 at 6 50 43 PM" src="https://user-images.githubusercontent.com/114160320/206813320-e7161612-f6da-449d-9849-a358093672ca.png">
<img width="72" alt="Screen Shot 2022-12-09 at 6 50 53 PM" src="https://user-images.githubusercontent.com/114160320/206813331-556e0086-f5ec-4ad9-abbf-e3f5b438abc1.png">
<img width="88" alt="Screen Shot 2022-12-09 at 6 51 03 PM" src="https://user-images.githubusercontent.com/114160320/206813348-a2b93d49-7e30-4f6d-b6d4-3b72ab41441a.png">

### Add Avatar Icons
You can find images for the Avatar Icons folder online. For example, we used some of these:
<img width="95" alt="Screen Shot 2022-12-09 at 6 55 14 PM" src="https://user-images.githubusercontent.com/114160320/206813658-f1c7d0f6-baf8-4512-8a1f-cc2b3e6260ef.png">
<img width="110" alt="Screen Shot 2022-12-09 at 6 55 22 PM" src="https://user-images.githubusercontent.com/114160320/206813667-a226459d-71c6-45c7-af10-ff85656139cb.png">

### Find Images of Cards Online
You can find images for the WarGameFolder online as well. You will need a 2 of clubs, 3 of diamonds, 4 of spades, 5 of hearts, 6 of diamonds, 7 of clubs, 8 of hearts, 9 of spades, 10 of diamonds, and a Jack, Queen, King, and Ace.  These cards will be used to depict whether or not a player won in a round. 

### Add Color Sets in Assets Folder 
Now, you can add color sets in the assets folder. Our color set an example here is called "P1".

Within the Assets folder, find the plus symbol near the bottom of the screen and select 'Color Set'. From here, you can set the various appearances to whatever color you desire using the attribute tab on the right side. In this case, the color will be set to a pinkish color, Color(red: 0.892, green: 0.309, blue: 0.477).

![P1Color](https://user-images.githubusercontent.com/90477934/206828280-56976f08-70ad-4860-bed9-6bfa80c33912.jpeg)

You also need a background image for the WarGameAssets Folder so save this image and add it to your WarGameFolder named background.png
![background](https://user-images.githubusercontent.com/114160320/206814003-122c8b91-c992-4cc4-80de-7c1c00319f13.jpg)

Lastly, for the Assets, add an icon image for a chest (chest.png), an image for a tank (tank.png), and an icon image for Poker (named poker-cards.png).

### Allow User to Edit Their Profile
Now we're going to go to our EditProfileModel and populate the code for the user to edit their profile. 

But first, add a file to the Models folder.
Click Models, Select File > New > SwiftFile and name it "EditProfileModel".

Delete pre-populated code and instead use this:

`import Combine`

`final class test:ObservableObject {`
    `@Published var var1:String = ""`
    `@Published var var2:String = ""`
`}`

### Populate the Code for EditProfileView
Now navigate to the EditProfileView in the Views folder. 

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


The above code organizes the profile view into a Vertical stack inside a ZStack. The Binding functionality of SwiftUI allows users to pass these values across the screen, in this case, profile photo, bio, status, and name are all passed from the EditProfileView to the MainContent view through their binding. You see in the last section struct EditProfileView_Previews: the EditProfileView contains those values to be passed. 

### Populate the Code for ContentView
Now navigate to your ContentView main view inside your Views folder.
Delete the code and replace it with the following:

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
`}`
`struct ContentView_Previews: PreviewProvider {`
    `static var previews: some View {`
        `ContentView()`
    `}`
`}`

### Populate the Code for WarGameView
This is where our images for your cards in your assets folder will be displayed and functionality to play against the computer is put. In this functionality, the player outputs a random card, and so does the computer. If the player's card is higher than the computer's, the player gets a token. This token count is kept track of using the '@Binding var playerToken:' Int variable. This is another example of SwiftUI methodology to use binding and State to pass across screens.

Again, the code is displayed inside a VStack inside of a Zstack.

**Delete the current contents of the file and add the following code**

import SwiftUI

struct WarGameView: View {
    //this property wrapper allows these values to be changed
    @State private var playerCard = "card5"
    @State private var cpuCard = "card9"
    @State private var playerScore = 0
    @State private var cpuScore = 0
    @Binding var playerToken: Int
    @State private var nickNameField: String = "You"
    @State var modal = false
    
    var body: some View {
        ZStack {
            Image("background").ignoresSafeArea()
            VStack {
                Spacer()
                Image(systemName: "info.circle")
                    .foregroundColor(.white)
                    .font(.title)
                    .padding(.leading, 290.0)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .onTapGesture {
                        self.modal.toggle()
                    }.sheet(isPresented: $modal){
                        WarModalView()
                    }
                Image("tank")
                    .resizable()
                    .aspectRatio(contentMode: .fill)
                    .frame(width: 140, height: 140)
                    .padding(.top, 16.0)
                    .shadow(color: Color.black.opacity(0.25),
                            radius: 10, x:0, y:10)
                Spacer()
                HStack {
                    Spacer()
                    Image(playerCard)
                    Spacer()
                    Image(cpuCard)
                    Spacer()
                }
                Spacer()
                Button(action: {
                
                    //Generate a random number 2-14
                    let playerRand = Int.random(in: 2...14)
                    let cpuRand = Int.random(in: 2...14)
                    //Update the cards
                    playerCard = "card" + String(playerRand)
                    cpuCard = "card" + String(cpuRand)
                    //Update the score
                    if playerRand > cpuRand{
                        playerScore += 1
                        playerToken += 1
                    }
                    else if cpuRand > playerRand{
                        cpuScore += 1
                    }
                }, label: {
                    Image("poker-cards")
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(width: 120, height: 120)
                })
                Spacer()
                HStack {
                    Spacer()
                    VStack {
                        Text(nickNameField).font(.system(size:24).bold())
                            .padding(.bottom, 2.0).foregroundColor(.white).font(.headline)
                        Text(String(playerScore)).foregroundColor(.white).font(.largeTitle)
                            .padding(.bottom, 16.0)
                    }
                    Spacer()
                    VStack {
                        Text("CPU").font(.system(size:22).bold())
                            .padding(.bottom, 2.0).foregroundColor(.white).font(.headline)
                        Text(String(cpuScore)).foregroundColor(.white).font(.largeTitle)
                            .padding(.bottom, 16.0)
                    }
                    Spacer()
                }
                Spacer()
            }
        }
    }
}

`struct WarGameView_Previews: PreviewProvider {`
    `static var previews: some View {`
        `WarGameView(`
            `playerToken: .constant(0)`
        `)`
    `}`
`}`

### Populate the Code for SlotsGameView
Next, Navigate to the SlotsGameView file in the Views folder.

This code populates the images for the slots with the images you chose for your fruit icons in your assets folder. **Make sure that the names of the files for your fruit images match the names referenced in the code to follow.**
You see in this view that the tokens are tracked here as well. This is again through the binding method of SwiftUI. @Binding var playerToken: Int

In this slots game, the computer randomizes which fruits are outputted on the screen, like in a normal slot game at the casino. If you get three in a row, you get two tokens. Those tokens are then passed along and added to your main ContentView. 

**Remove the current code in the SlotsGameView and replace it with the following**

//
//  SlotsGameView.swift
//  MobileSemesterProject
//
//  Created by Jazzmin Finney on 11/28/22.
//

import SwiftUI

struct SlotsGameView: View {
    
    @State var credits = 125
    @State var slot1 = 1
    @State var slot2 = 1
    @State var slot3 = 1
    @Binding var playerToken: Int
    @State var modal1 = false
    @State var gained = 0
    
    var body: some View {
        ZStack{
            Spacer()
            VStack(spacing: 20.0) {
             
                Image(systemName: "info.circle")
                    .foregroundColor(.white)
                    .font(.title)
                    .padding(.leading, 290.0)
                    .padding(.bottom, 0.0)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .onTapGesture {
                        self.modal1.toggle()
                    }.sheet(isPresented: $modal1){
                        SlotsModalView()
                    }
                Spacer()
                
                Image("machine")
                    .resizable()
                    .aspectRatio(contentMode: .fill)
                    .frame(width: 140, height: 140)
                    .shadow(color: Color.black.opacity(0.25),
                            radius: 10, x:0, y:10)
                Spacer()
                
                
                Text("Gained Token: \(gained)")
                
                HStack {
                    
                    Image("fruit\(slot1)")
                        .resizable()
                        .aspectRatio(contentMode: .fit)
                
                    Image("fruit\(slot2)")
                        .resizable()
                        .aspectRatio(contentMode: .fit)
                    
                    Image("fruit\(slot3)")
                        .resizable()
                        .aspectRatio(contentMode: .fit)
                }
                Spacer()
                Button("I'm feeling lucky") {
                    
                    // Randomize the numbers
                    slot1 = Int.random(in: 1...3)
                    slot2 = Int.random(in: 1...3)
                    slot3 = Int.random(in: 1...3)
                    
                    // Update credits based on match or not
                    if slot1 == slot2 && slot2 == slot3 {
                        // Match
                        playerToken += 2
                        gained += 2
                    }

                }
                // Set padding for all edges
                .padding()
                // Then adjust the left and right padding to be bigger
                .padding([.leading, .trailing], 40)
                .foregroundColor(.white)
                .background(Color(red: 0.819, green: 0.008, blue: 0.247))
                .cornerRadius(25)
                .font(.system(size: 18, weight: .bold, design: .default))
                Spacer()
            }
            Spacer()
        }
        .background(Color(red: 0.892, green: 0.309, blue: 0.477))
       
    }
}
struct SlotsGameView_Previews: PreviewProvider {
    static var previews: some View {
        SlotsGameView(
            playerToken: .constant(0)
        )
    }
}


### Add Instructions for War Game
Now we are going to add our instructions modal for the War game.
Navigate to the WarModalView file. The View is accessed inside the WarGameView by clicking on the information icon. Modals are shown by calling the sheet() modifier on a view. The sheet() modifier takes an isPresented binding. This can be seen in the WarGameView VStack. You see in the code below, the information modal is again accessing the "background" image that you put into your assets folder, so make sure you have it labeled background. 

**Replace all code in the file with the following code**

import SwiftUI

struct WarModalView: View {
    var body: some View {
        
        ZStack {
            Image("background").ignoresSafeArea()
           
            VStack{
                Spacer()
                HStack{
                    Text("Welcome to War!").font(.system(size:40).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 60.0)
                    
                    Image(systemName: "face.smiling")
                        .foregroundColor(.white)
                        .font(.system(size:40).bold())
                        .padding(.bottom, 60.0)
                    
                }
                
                
                Text("Here are the insights:").font(.system(size:25).bold())
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding()
                
                Text("You will play the ever-iconic card game of War against our state of the art CPUs.").font(.system(size:25))
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                
                Text("*To Play - Tap on the dealer's cards to deal the next round.").font(.system(size:25).bold())
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                
                Text("If you win the hand, a point will be awarded to you. Likewise, if you lose the hand, a point will be awarded to the CPU.").font(.system(size:25))
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                
                Text("For every point you win, one (1) token will be added to your chest.").font(.system(size:25))
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                Spacer()
            }
        }
    }
    
    struct WarModalView_Previews: PreviewProvider {
        static var previews: some View {
            WarModalView()
        }
    }
}

### Add Instructions for the Slots Game
Now we are going to add our instructions modal for the Slots game.
Navigate to the SlotsModalView file.

**Replace all code in the file with the following code**

import SwiftUI

struct SlotsModalView: View {
    var body: some View {
        ZStack {
            VStack{
                Spacer()
                HStack{
                    Text("Welcome to Slots!").font(.system(size:40).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 60.0)
                    
                    Image(systemName: "face.smiling")
                        .foregroundColor(.white)
                        .font(.system(size:40).bold())
                        .padding(.bottom, 60.0)
                    
                }
                
                
                Text("Here are the insights:").font(.system(size:25).bold())
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding()
                
                Text("Your task is to play the classic Slots machine and try your best at luck.").font(.system(size:25))
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                
                Text("*To Play - Tap on the 'I'm feeling Lucky' button to spin the next set.").font(.system(size:25).bold())
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                
                Text("If you hit three (3) identital icons in a row, two (2) tokens will be added to your chest.").font(.system(size:25))
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                
                Text("Your gained tokens will also be shown above the three icons for your current game, but it will reset for each session.").font(.system(size:25))
                    .foregroundColor(.white)
                    .shadow(color: Color.black.opacity(0.2),
                            radius: 10, x:0, y:5)
                    .padding([.leading, .trailing], 30)
                    .padding(.bottom, 10.0)
                Spacer()
            }
        }.background(Color(red: 0.892, green: 0.309, blue: 0.477)).ignoresSafeArea()
    }
}

struct SlotsModalView_Previews: PreviewProvider {
    static var previews: some View {
        SlotsModalView()
    }
}


### Design the Leaderboard View
Lastly, we are going to design the LeaderboardView.
Navigate to the LeaderboardView and add the following code: 

import SwiftUI

struct LeaderboardView: View {
    
    @State private var selectedPfp: String = "user1"
    @State private var nickNameField: String = "player"
    @State private var pToken: Int = 0
  
    
    var body: some View {
        ZStack{
            
            VStack{
                HStack{
                    Text("LEADERBOARD").font(.system(size:35).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 25.0)
                }
                
                
                HStack{
                    Text("1.").font(.system(size:40).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 10.0)
                    Image("snake")
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(width: 50, height: 50)
                        .clipShape(Circle())
                        .clipped()
                        .padding()
                    VStack{
                        Text("Sammity1999").font(.system(size:25).bold())
                            .foregroundColor(.white)
                            .shadow(color: Color.black.opacity(0.2),
                                    radius: 10, x:0, y:5)
                        Text("Hi, I'm Sam aka the g..").font(.system(size:15).bold())
                            .foregroundColor(.white)
                            .shadow(color: Color.black.opacity(0.2),
                                    radius: 10, x:0, y:5)
                            .padding(.bottom, 10.0)
                    }
                    
                    Spacer()
                    
                    Text("576").font(.system(size:25).bold()).fontWeight(.heavy).foregroundColor(Color(hue: 0.126, saturation: 0.741, brightness: 0.974))
                        .shadow(color: Color.black.opacity(0.25),
                                radius: 10, x:0, y:0)
                    
                }
                
                HStack{
                    Text("2.").font(.system(size:40).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 10.0)
                    Image("weasel")
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(width: 50, height: 50)
                        .clipShape(Circle())
                        .clipped()
                        .padding()
                    VStack{
                        HStack{
                            Text("Martín02").font(.system(size:25).bold())
                                .foregroundColor(.white)
                                .shadow(color: Color.black.opacity(0.2),
                                        radius: 10, x:0, y:5)
                            Spacer()
                        }

                        Text("Check my twitch @Ma..").font(.system(size:15).bold())
                            .foregroundColor(.white)
                            .shadow(color: Color.black.opacity(0.2),
                                    radius: 10, x:0, y:5)
                            .padding(.bottom, 10.0)
                    }
                    
                    Spacer()
                    
                    Text("334").font(.system(size:25).bold()).fontWeight(.heavy).foregroundColor(Color(hue: 0.126, saturation: 0.741, brightness: 0.974))
                        .shadow(color: Color.black.opacity(0.25),
                                radius: 10, x:0, y:0)
                    
                }
                
                HStack{
                    Text("3.").font(.system(size:40).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 10.0)
                    Image("dog2")
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(width: 50, height: 50)
                        .clipShape(Circle())
                        .clipped()
                        .padding()
                    VStack{
                        HStack{
                            Text("TopFlank").font(.system(size:25).bold())
                                .foregroundColor(.white)
                                .shadow(color: Color.black.opacity(0.2),
                                        radius: 10, x:0, y:5)
                            Spacer()
                        }
                        HStack{
                            Text("#1 ranked Hanzo").font(.system(size:15).bold())
                                .foregroundColor(.white)
                                .shadow(color: Color.black.opacity(0.2),
                                        radius: 10, x:0, y:5)
                                .padding(.bottom, 10.0)
                            Spacer()
                        }
                    }
                    
                    Spacer()
                    
                    Text("330").font(.system(size:25).bold()).fontWeight(.heavy).foregroundColor(Color(hue: 0.126, saturation: 0.741, brightness: 0.974))
                        .shadow(color: Color.black.opacity(0.25),
                                radius: 10, x:0, y:0)
                    
                }
                
                HStack{
                    Text("4.").font(.system(size:40).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 10.0)
                    Image("user1")
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(width: 50, height: 50)
                        .clipShape(Circle())
                        .clipped()
                        .padding()
                    Text("user3645262").font(.system(size:25).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 10.0)
                    
                    Spacer()
                    
                    Text("200").font(.system(size:25).bold()).fontWeight(.heavy).foregroundColor(Color(hue: 0.126, saturation: 0.741, brightness: 0.974))
                        .shadow(color: Color.black.opacity(0.25),
                                radius: 10, x:0, y:0)
                    
                }
                
                HStack{
                    Text("5.").font(.system(size:40).bold())
                        .foregroundColor(.white)
                        .shadow(color: Color.black.opacity(0.2),
                                radius: 10, x:0, y:5)
                        .padding(.bottom, 10.0)
                    Image("cat")
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(width: 50, height: 50)
                        .clipShape(Circle())
                        .clipped()
                        .padding()
                    VStack{
                        Text("Glitzykitty_9").font(.system(size:25).bold())
                            .foregroundColor(.white)
                            .shadow(color: Color.black.opacity(0.2),
                                    radius: 10, x:0, y:5)
                        Text("14 y/o AHS Cheer! :)").font(.system(size:15).bold())
                            .foregroundColor(.white)
                            .shadow(color: Color.black.opacity(0.2),
                                    radius: 10, x:0, y:5)
                            .padding(.bottom, 10.0)
                    }
                    
                    Spacer()
                    
                    Text("13").font(.system(size:25).bold()).fontWeight(.heavy).foregroundColor(Color(hue: 0.126, saturation: 0.741, brightness: 0.974))
                        .shadow(color: Color.black.opacity(0.25),
                                radius: 10, x:0, y:0)
                    
                }
                
                Spacer()
                
                
                
            }
        }.padding()
            .background(Color(red: 0.892, green: 0.309, blue: 0.477))
            .shadow(color: Color.black.opacity(0.1),
                    radius: 10, x:0, y:8)
        
    }
    
    struct LeaderboardView_Previews: PreviewProvider {
        static var previews: some View {
            LeaderboardView()
        }
    }
}

## Conclusion
In this tutorial, we walked through some of the most important SwiftUI features such as creating different views for the war game and slots game, their respective modal views that show the instructions, profile view, and leaderboard view. We also covered some key distinctions associated with SwiftUI such as how the stacks work and the variables in regard to @Binding and @State.

Additionally, the leaderboard could be further developed by integrating both Firebase and CocoaPods which would allow data to be saved, stored, and secured. By integrating these third-party components with the app, the user would then be able to actually see how they rank up against other individuals. 

[GitHub Repo Link](https://github.com/JazzminFinney/CIS357SemesterProject)

## See Also
* [SwiftUI Tutorials by Apple](https://developer.apple.com/tutorials/swiftui)
* [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
* [SwiftUI WWWDC22 Videos](https://developer.apple.com/videos/)
* [SwiftUI Developer Forums](https://developer.apple.com/forums/tags/swiftui/)