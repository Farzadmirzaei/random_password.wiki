import os
import random
import string

setting={
    "number" : True,
    "symbol" : True,
    "lower" : True,
    "upper" : True,
    "space" : False, 
    "length" : 8
 }

MIN_PASS=4
MAX_PASS=30


def clear_traminal():
    os.system("cls")

def len_of_password(item , default ,min_pass= MIN_PASS , max_pass=MAX_PASS):
    while True:
        pass_len=input('enter length of password. (enter : default) : ')
        
        if pass_len=="":
            return default
        
        if pass_len.isdigit():
            password_len=int(pass_len)
            if min_pass<= password_len <max_pass:
                return int(password_len)
            print(f"password between {min_pass} and {max_pass}")   
        else:  
            print("input number please!")
        print("try again")
    
    
def say_ok_or_no(item,defalut):
    while True:
        user_input=input(f"inculde {item} ? "
                         " default value : {defalut}. "
                         "(y : yes , n : no , enter : default ) : ")
        
        if user_input=="":
            return defalut
        
        if user_input in ["y" , "n"]:
            return user_input=="y"
        print("invalid input. try again")
            
            
def get_setting(setting) : 
    for item , defalut in setting.items() : 
        if item !="length" :
            user_ask=say_ok_or_no(item , defalut)
            setting[item]=user_ask
        else:
            password_lengh=len_of_password(item , defalut)
            setting[item]=password_lengh
            

def upper_true():
    return random.choice(string.ascii_uppercase)
def lower_true():
    return random.choice(string.ascii_lowercase)

def number_true():
    return random.choice(string.digits)

def symbol_true() : 
    return random.choice(string.punctuation)

def random_choice(choices) : 
    choice=random.choice(choices) 
    
    if choice=="upper":
        return upper_true() 
    if choice=="lower":
        return lower_true()
    if choice=="number" : 
        return number_true()
    if choice=="symbol":
        return symbol_true()
    if choice=="space":
        return " "
          
def make_password(setting) : 
    result=""
    password_lengh=setting["length"]
    
    choice=list(filter(lambda x : setting[x]  , ["upper" , "lower" , "number" , "symbol" , "space"]))
    
    for _ in range(password_lengh) : 
        result+=random_choice(choice)
        
    return result
        
def ask_any_pass():
    while True:
        ask_user=input("do you wanna new password ?  (y : yes , n : no , enter : yes) :")
        if ask_user in ["y" , "n" , '']:
            if ask_user=="n":
                return False
            return True
        else:
            print("choice from (y : yes , n : no , enter : yes) ")
        
def loop_for_password(setting):
    while True:
        print(f"password : {make_password(setting)}")
        if ask_any_pass()==False:
            break
        
        
def run():
    clear_traminal()      
    get_setting(setting)
    loop_for_password(setting)
    (make_password(setting))
    
run()
