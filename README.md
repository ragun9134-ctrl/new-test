import cv2
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import streamlit as st
from PIL import Image

def get_hairstyles(face_shape):
    hairstyles = {
        "round":("Layer Cut","Side Part","Pompadour","Long Straight Hair"),
        "oval":("Quiff","Buzz Cut","Curtain Hair","Bob Cut"),
        "square":("Textured Crop","Fringe","Side Swept Hair","Soft Layers"),
        "heart":("Side Bangs","Wavy Hair","Medium Layers"),
        "diamond":(Pixie Cut","Curly Hair","Side Fringe"),
    }
    return hairstyles.get(face_shape.lower(), [])

def main():
    print("\nHAIRSTYLE SUGGESTION SYSTEM")
    name=input("Enter Your Name: ")
    age=input("Enter Your Age: ")
    gender=input("Enter Gender: ")
    face=input("Enter Face Shape: ")
    styles=get_hairstyles(face)
    print("\nCustomer Details")
    print("Name:",name)
    print("Age:",age)
    print("Gender:",gender)
    print("Face Shape:",face)
    if styles:
        print("\nRecommended Hairstyles")
        for i,s in enumerate(styles,1):
            print(f"{i}. {s}")
    else:
        print("Invalid Face Shape!")

def update_topic():
    print("\nUpdate Hairstyle Details")
    print("Topic:",input("Enter hairstyle topic: "))
    print("Hairstyle:",input("Enter new hairstyle: "))
    print("Time:",input("Enter haircut time (minutes): "))
    print("Cost: ₹",input("Enter haircut cost: "))
    print("Status: Updated Successfully")

def hairstyle_hours():
    h=input("Enter Hairstyle: ").lower()
    times={"buzz cut":1,"crew cut":1.5,"pompadour":2,"layer cut":2.5,"fade cut":1.5}
    print("Required Time:",times.get(h,1),"hour(s)")

def hairstyle_results():
    face=input("Enter Face Shape: ").lower()
    rec={"oval":"Pompadour, Quiff","round":"Side Part, Faux Hawk","square":"Crew Cut, Buzz Cut","heart":"Fringe, Layered Cut"}
    print("Recommended Hairstyle:",rec.get(face,"Classic Haircut"))

def haircutting_module():
    haircut=input("Enter Haircut Style: ").lower()
    data={"buzz cut":(200,30),"crew cut":(300,45),"pompadour":(500,60),"fade cut":(400,50)}
    price,time=data.get(haircut,(250,40))
    print("Price: ₹",price)
    print("Time:",time,"minutes")

def hairstyle_customer_care():
    name=input("Enter Customer Name: ")
    print("Customer:",name)
    print("Customer Care: 1800-123-4567")

def menu():
    while True:
        print("\n1.Hairstyle Suggestion\n2.Main\n3.Update\n4.Hours\n5.Results\n6.Haircut Module\n7.Customer Care\n8.Exit")
        c=input("Enter your choice: ")
        if c=="1":
            face=input("Enter Face Shape: ")
            print(get_hairstyles(face))
        elif c=="2": main()
        elif c=="3": update_topic()
        elif c=="4": hairstyle_hours()
        elif c=="5": hairstyle_results()
        elif c=="6": haircutting_module()
        elif c=="7": hairstyle_customer_care()
        elif c=="8":
            print("Thank You!")
            break
        else:
            print("Invalid Choice")

if __name__=="__main__":
    menu()
#exit
