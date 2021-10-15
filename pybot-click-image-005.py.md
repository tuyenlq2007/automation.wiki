005.py
`
import cv2 as cv
import numpy as np
import os
#from time import time
import time
from windowcapture import WindowCapture
from vision import Vision
import pyautogui


# Change the working directory to the folder this script is in.
# Doing this because I'll be putting the files from each video in their own folder on GitHub
os.chdir(os.path.dirname(os.path.abspath(__file__)))


# initialize the WindowCapture class
wincap = WindowCapture('Python39')
# initialize the Vision class
v1 = Vision('opencv.JPG')
v2 = Vision('Scripts.JPG')

'''
# https://www.crazygames.com/game/guns-and-bottle
wincap = WindowCapture()
vision_gunsnbottle = Vision('gunsnbottle.jpg')
'''

#loop_time = time()
while(True):

    # get an updated image of the game
    screenshot = wincap.get_screenshot()

    # display the processed image
    points1 = v1.find(screenshot, 0.5, 'rectangles')
    points2 = v2.find(screenshot, 0.5, 'rectangles')
    #points = vision_gunsnbottle.find(screenshot, 0.7, 'points')
    screen_x, screen_y = wincap.get_screen_position(points1[0])
    pyautogui.moveTo(x=screen_x, y=screen_y)
    time.sleep(5)
    screen_x, screen_y = wincap.get_screen_position(points2[0])
    pyautogui.moveTo(x=screen_x, y=screen_y)
    #pyautogui.click(points[0])
    # debug the loop rate
#    print('FPS {}'.format(1 / (time() - loop_time)))
#    loop_time = time()

    # press 'q' with the output window focused to exit.
    # waits 1 ms every loop to process key presses
    if cv.waitKey(1) == ord('q'):
        cv.destroyAllWindows()
        break

print('Done.')

`