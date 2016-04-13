Personal project

import pygame
import time
from pygame.locals import *
from daemon import *
pygame.init()
screen = pygame.display.set_mode((400,320))
pygame.font.init()
pygame.display.update()
pygame.mouse.set_visible(False)
fontpath = pygame.font.match_font('Candara')
font = pygame.font.Font(fontpath,60)
fontSM = pygame.font.Font(fontpath,18)
colourBlack = (0,0,0)
colourWhite = (255,255,255)

class MyDaemon():
	def start(self):
		i=0
		while True:
			screen.fill(colourBlack)
			if(i==0):
				icon = "storm.png"
				i=1
			else:
				icon = "cloud.png"
				i=0
			logo = pygame.image.load(icon).convert()
			screen.blit(logo,(136,20))
			
			text_surface = font.render("25 C",True,colourWhite)
			screen.blit(text_surface,(160,180))
			text_surface = fontSM.render("temps mitige jusqu'a 16h",True,colourWhite)
			screen.blit(text_surface, (100,250))
			
			pygame.display.update()
			time.sleep(10)
			
if __name__ == "__main__":
	daemon = MyDaemon()
	daemon.start()