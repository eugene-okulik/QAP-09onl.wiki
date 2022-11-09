# 1
I'm trying to scrape a store 'konga.com' with selenium but when I try to get all the elements with common class name, I get 0 response and some error.
```
from selenium import webdriver

import time

from selenium.webdriver.chrome.service import Service

from selenium.webdriver.common.by import By

url = 'https://www.konga.com/search?search=IPHONES'


service = Service(executable_path="C:/driver/chromedriver_win32/chromedriver.exe")

driver = webdriver.Chrome(service=service)

driver.get(url)

time.sleep(10)

driver.maximize_window()


product_cards = driver.find_elements(By.CLASS_NAME, 'bbe45_3oExY _22339_3gQb9')

time.sleep(10)
print(len(product_cards))
```
# 2
I'm using Selenium to gather the difference in total price of several items (including taxes and shipping cost) from a Shopify based website. I've so far successfully been able to add items to my cart. This requires adding the selected items to the cart, and then going to the checkout page, updating city, zip, and state, and finally ending on the finalize page to capture the total.
Initially, my code was successfully running well enough to get me to the checkout page, but was unable to locate elements to send the keys I needed. While working on solving that, something changed and suddenly stopped locating the checkout button at all.
From what I have been looking into, it feels the issue might be that need to switch frames - indeed when you click the cart button, a side bar pops up with the button needed to go to checkout. I've been expecting the html and can't for the life of me find these things within a frame tag. I've also been using time.sleep() to allow things time to load, as well as scroll to bring things into view and still, no luck.
Here is what my code looks like:
```
    url = 'https://americanbarbell.com/products/american-barbell-cast-kettlebell'
    index_list = [('4KG',1),('12KG,4)]
    smallerlist = ['4KG', '12KG']
    path = "C:\Program Files (x86)\msedgedriver.exe"
    driver = webdriver.Edge(path)
    driver.get(url)
    time.sleep(1)
    
    driver.refresh()  ###I have this here because a pop up comes up when the webdriver opens the page, and this was a workaround to actually close it

    
    time.sleep(1)
    
    driver.execute_script("window.scrollTo(0, 550)") 
    
 
    for item in smallerlist:
        for tup in index_list:
            if item == tup[0]:
                n = tup[-1]
               
        
        time.sleep(2)
        
      
        driver.find_element(By.XPATH, '//*[@id="product_form_377205240"]/div[2]/div/div/div').click()
        time.sleep(2)
        
        
        driver.find_element(By.XPATH, f'//*[@id=\"377205240-weight\"]/li[{n}]/div').click()
        
        time.sleep(1)
        
        
        
        add_cart = driver.find_element(By.XPATH, '//*[@id="product_form_377205240"]/div[3]/button')
        driver.execute_script("arguments[0].click();", add_cart)
        
        time.sleep(3)
        
        driver.refresh()
    
    
        checkout = driver.find_element(By.XPATH,'/html/body/div[2]/div[5]/div[3]/div/form/div[2]/div[2]/div[3]/div[2]').click()
        
```
and I get the error:
```
Message: no such element: Unable to locate element: {"method":"xpath","selector":"/html/body/div[2]/div[5]/div[3]/div/form/div[2]/div[2]/div[3]/div[2]"}
```
I've also tried the XPATH:
```
/html/body/div[3]/div[5]/div[3]/div/form/div[2]/div[2]/div[3]/div[2]/button
```
Which returns the same error
# 3
I want to make a monitor that checks for the change in text of specific element and then prints new text. I know how to check what is currently in the element but I dont know how to compare that to a new change and give me an update. Does anyone know how I could do this? This the current code I have written for finding the text of the element and storing it in a variable but im not sure what to do next
```
 driver = webdriver.Chrome(
        executable_path=r"ChromePath, options=option)
 driver.get("Mywebsite")
 sleep(3)
 link = driver.find_element("xpath", 'xpath goes here')
 link.click()
 sleep(2)
 text = driver.find_element("id", 'name')
 text.send_keys("what im searching for")
 sleep(2)
 button = driver.find_element('id', "name")
 button.click()
 sleep(2)
 element = driver.find_element("xpath", 'xpath goes here')
 currentText = element.text #current text of element
```