Hi, I'm Sean. I've included a brief overview of how to run the app with Uvicorn.

The general command structure to run this code on a local machine is as follows:
```
python3 -m venv .venv
source .venv/bin/activate
python -m pip install fastapi "uvicorn[standard]"
python -m uvicorn main:app --reload
```




To start, make a blank folder directory and extract all of the files there.
Navigate to that directory and make a python virtual environment if you don't have one already.

> It's worth noting that the virtual environment we used may be part of the files already, but may be broken. 
> You may have to delete the virtual environment folder and remake the directory for it.
> Make sure to install the dependencies for the application (FastAPI and Uvicorn)

<img width="1505" height="427" alt="image" src="https://github.com/user-attachments/assets/46b7de9e-29f1-444b-86b3-7d69be8d3806" />





Once the virtual environment is up, you can run the command to start the application with uvicorn. You should see a local IP on the command line, and the server begins listening for clients.
<img width="1514" height="194" alt="image" src="https://github.com/user-attachments/assets/1a44a98e-25c3-4313-9703-79fc532f05d6" />



Whenever you open the http link on your machine, you should see that a new user has connected.
<img width="1504" height="355" alt="image" src="https://github.com/user-attachments/assets/730ea840-b045-4301-a3f3-121fadfc9f9d" />




There's a DEBUG field in the main.py program that, when set to True, removes the input delay that users are given after they click a pixel. Use that if you want to test the app working in a reasonable time.

