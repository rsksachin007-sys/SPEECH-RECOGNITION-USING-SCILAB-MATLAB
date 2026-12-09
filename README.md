# EXPT-5-Speech-Recognition-using-Python

# AIM: 

# To perform and verify speech recognition using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

print("Attempting to recognize speech...")
try:
    text = r.recognize_google(audio)
    print("Recognized Text:")
    print(text)
except sr.UnknownValueError:
    print("Google Speech Recognition could not understand audio")
except sr.RequestError as e:
    print(f"Could not request results from Google Speech Recognition service; {e}")

# OUTPUT: 

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/37e63189-d107-47ad-bcbd-3e262605a136" />

# RESULT: 
Thus the speech recognition using SCILAB was performed and verified.
