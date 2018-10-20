
;
; 9032P.asm
;
; Created: 2018/10/9 22:06:13
; Author : Minghui OUYANG 
;STUDENT NUMBER: Z5130077
;
;THIS PROGRAM IS DEMONSTRATE A GAME -- THREE CUP GAME
;
;HOW TO LINK:
;BUTTON0: PORTD RXD4  -- INPUT PB0 
;LED:     PortL 0567-1234   -- LED    2345-6789,
;KEYPAD:  PORTK 0-7   -- C3-0 R3-0,
;LCD:     LCDDATA 0-7 -- PORTF 0-7, LCDCONTROL BE-RS -- PORTA 4-7
;MOTOR:   OpE -- +5v, OpO -- PORTD RXD3, MOT -- PORTC
;Timer5 create PWM

.include "m2560def.inc"
;=================================DEFINE=====================================
.def temp = r16
.equ loop_count = 500   ;the loop times   1/2 s
.def onoff = r2
.EQU PATTERN1 = 0b00001000 ; 0b00000001
.EQU PATTERN2 = 0b00010000 ; 0b00000010
.EQU PATTERN3 = 0b00100000 ; 0b00000100
.def cup = r3
.def score = r17
.def clean = r8
.def tryagain = r10 
;++++++++read keypad and other operations
.def row = r22   	; current row number
.def col = r23		; current column number
.def  rmask = r18	; 	mask for current row during scan
.def  cmask = r19	; 	mask for current column during scan
.def	temp1 = r20 ;	store temporary value
.def	digit = r21 ;	store temporary value of digit
.equ PORTFDIR = 0xF0   ; PF7-4: output, PF3-0, input  (  0xF0: 1111 0000 ==>PortF(0:3(all 0) 4:7(all 1))  )
.equ ROWMASK =0x0F     ; for the and operation with the bits( obtaining input from Port F)
.equ INITCOLMASK = 0xEF  ; scan from the leftmost column, 1110 1111
.equ INITROWMASK = 0x01  ; scan from the top row, 0000 0001
;;;\keypad

.cseg
.org 0x0000 
;JUMP TO RESET
JMP RESET

;OPEN INTERRUPT0&1 FUNCTION
.ORG INT0addr		
	jmp EXT_INT0    
	JMP EXT_INT1

;=================================MACRO=====================================

.macro clearAll
	clr r2
	clr r3
	clr r8
	clr tryagain
	clr r16
	clr r17
	clr r18
	clr r19
	clr r20
	clr r21
	clr r22
	clr r23
	clr r24
	clr r25
.endmacro
;half second delay    HSDelay
.macro SomeDelay
push r20
push r22
push r23
push r24
push r25
ldi r22, low(@0) ; 1 cycle  countL=r24
ldi r23, high(@0);countH = r25
clr r25 ; 1 iH = r23
clr r24;r22 = iL
loop:                           ;100000*256*4     (5 cycle in normal loop + 6 *164 + 1)*10000 +4 final   about 1 second
cp  r24,r22;iL, countL ; 1                ;  here has 3 cycles   1
cpc r25,r23;iH, countH                      ;                 1
brsh done ; 1, 2 (if branch)            ;             1/2
adiw r25:r24 , 1;iH:iL, 1                      ;   2

lo:      ;in total there are 8 cycles
	dec r20 ;count  ++1                                      ;1
	nop                                                    ;1
	cpi r20,0                                        ;1
	breq loop  ;if r20==0  then break                 ;1/2
	rjmp lo ; r20>0                              ;2
done:
pop r25
pop r24
pop r23
pop r22
pop r20
.endmacro

;;;SET PWM OUTPUT;;;;;
.macro SetPWMOutput
push temp
	ldi temp , @0 ;the value controls the PWM duty cycle
	sts OCR5AH , temp
	sts OCR5BH , temp
	sts OCR5CH , temp
	ldi temp,  @1  
	sts OCR5AL , temp
	sts OCR5BL , temp
	sts OCR5CL , temp
pop temp
.endmacro
;=============================LCD============================================
;;;;;;;;;;;;;;do lcd command;;;;;;;;;;;;;;;
.macro do_lcd_command
	push temp
	ldi r16, @0  ;@0 is passing parameter   is a value
	rcall lcd_command    ;relative call subroutine
	rcall lcd_wait       ;for any lcd instruction we need wait-delay to ensure the operation is done 
	pop temp
.endmacro
;;;;;;;;;;;;;do lcd data;;;;;;;;;;;;;;;;;
.macro do_lcd_data
	push temp
	mov r16,@0  ;@0 is passing parameter is a register
	rcall lcd_data    ;relative call subroutine
	rcall lcd_wait       ;for any lcd instruction we need wait-delay to ensure the operation is done 
	pop temp
.endmacro
;;;;;;;;;;;store data from device to memory  good idea
.macro STORE
.if @0 > 63
sts @0, @1      ; store from direct to data space
.else
out @0, @1    ;store to i/o location
.endif
.endmacro
;;;;;;;;;;load data to device  from  memory
.macro LOAD
.if @1 > 63
lds @0, @1
.else
in @0, @1
.endif
.endmacro

;;;;;;;;;;;;;;;;;;;;set bits for instruction register;;;;;;;;;;
.equ LCD_RS = 7		;REGISTER SELECT 
					;0-INSTRUCTION REGISTER AND BUSY FLAG ADDRESS COUNTER(READ); 1-DATA REGISTER
.equ LCD_E  = 6		;ENABLE-OPERATION START SIGNAL( FOR DATA READ-1/WRITE-0 )
.equ LCD_RW = 5		;SET READ-1 OR WRITE-0
.equ LCD_BE = 4		;DOES NOT USED IN HERE
;;;;;;;;;;;;;;;;;lcd set;;;;;;;;;;;;;;;;;;
.macro lcd_set
	sbi PORTA , @0
.endmacro
;;;;;;;;;;;;;;;;;lcd clear;;;;;;;;;;;;;;;;;;
.macro lcd_clear
	cbi PORTA , @0
.endmacro
;;;;;;;FUNCTION: Send a command to the LCD (r16);;;;;;;;
lcd_command:
	out PORTF, r16
	nop
	lcd_set LCD_E
	nop
	nop
	nop
	lcd_clear LCD_E
	nop
	nop
	nop
	ret			;subroutine return
;;;;;;;FUNCTION: Send a data to the LCD (r16);;;;;;;;
lcd_data:
	out PORTF, r16
	lcd_set LCD_RS     ;SET REGISTER SELECT
	NOP
	NOP	
	nop
	lcd_set LCD_E		;SET ENABLE LCD:OPERATION START SIGNAL FOR DATA READ OR WRITE 
	nop
	nop
	nop
	lcd_clear LCD_E
	nop
	nop
	nop
	lcd_clear LCD_RS
	ret			;subroutine return
;;;;;;;FUNCTION: lcd wait;;;;;;;;
lcd_wait:
	push r16
	clr r16
	out DDRF, r16      ;set portf for input
	out PORTF, r16		;clear portf
	lcd_set LCD_RW     ;set command port  RW bit for 1
;;;;;;;;lcd_wait_loop;;;;;
lcd_wait_loop:
	nop
	lcd_set LCD_E
	nop
	nop
	nop
	in r16 , PINF
	lcd_clear LCD_E
	sbrc r16,7   ;skip if the bit7 of register16 is clear 0
	rjmp lcd_wait_loop
	lcd_clear LCD_RW
	ser r16  ;set register r16
	out DDRF ,r16
	pop r16
	ret

.equ F_CPU = 16000000
.equ DELAY_1MS = F_CPU / 4 / 1000 - 4
;; 4 cycles per iteration - setup/call-return overhead
;;;;;;;;;;;;;;;;;;function sleep_1ms;;;;;;;;;;;;;;;
sleep_1ms:
	push r24        ;use stack for save important values
	push r25
	ldi r25, high(DELAY_1MS)
	ldi r24, low(DELAY_1MS)
delayloop_1ms:
	sbiw r25:r24,1    ;substract 1 immediately for 1word(2bytes)
	brne delayloop_1ms
	pop r25
	pop r24
	ret
;;;;;;;;;;;;;;;;;;function sleep_5ms;;;;;;;;;;;;;;;
sleep_5ms:
	rcall sleep_1ms
	rcall sleep_1ms
	rcall sleep_1ms
	rcall sleep_1ms
	rcall sleep_1ms
	ret
 ;;;;;;;;;;;;;;;;;;function sleep_15ms;;;;;;;;;;;;;;;
sleep_15ms:
	rcall sleep_5ms
	rcall sleep_5ms
	rcall sleep_5ms
	ret

;=================================INTERRUPT=====================================
;====interrupt0 for start oor stop the game===
;===EXT_INT0===GETTING VALUE FROM BUTTON0 INTO RXD4 
EXT_INT0:
CLI
push temp
ldi temp , 0xFF
mov onoff , temp
SomeDelay 2500   ;TWO AND A Half Second Delay
pop temp
SEI
reti
;===EXT_INT1===GETTING VALUE FROM MOTOR-OPO INTO RXD3
EXT_INT1:
CLI
push temp
mov temp , cup
cpi temp , PATTERN1
breq p2
cpi temp , PATTERN2
breq p3
cpi temp , PATTERN3
breq p1
p1:
	ldi temp , PATTERN1
	rjmp int1break
p2:
	ldi temp , PATTERN2
	rjmp int1break
p3:
	ldi temp , PATTERN3
	rjmp int1break
int1break:
mov cup , temp  ;RESTORE PATTERN INTO CUP REGISTER
pop temp
SEI
reti
;=================================DISPLAY_SCORE=================================
.macro DISPLAY_SCORE
	push temp1
	push temp
	;push digit
	push score
	
	do_lcd_command 0b11000000       ;second line

	ldi temp1,'S'
	do_lcd_data   temp1
	ldi temp1,'C'
	do_lcd_data   temp1
	ldi temp1,'O'
	do_lcd_data   temp1
	ldi temp1,'R'
	do_lcd_data   temp1
	ldi temp1,'E'
	do_lcd_data   temp1
	ldi temp1,':'
	do_lcd_data   temp1
	ldi temp1,' '
	do_lcd_data   temp1
	
	clr temp1
	mov temp1 , @0
	cpi temp1 , 100
	brsh threedigits
	cpi temp1 , 10
	brsh twodigits
	jmp onedigit

 threedigits:
	clr digit
	loop2:
		cpi temp1,100
		brlo savethree
		sub2:
			inc digit
			subi temp1,100
			rjmp loop2 
savethree: 
	ldi temp,'0' 
	add temp,digit
	do_lcd_data   temp
 	jmp two

 twodigits:
	ldi temp,' '
	do_lcd_data   temp 
two:
	clr digit
	loop3:
		cpi temp1,10
		brlo savetwo
		sub3:
			inc digit
			subi temp1,10
			rjmp loop3 
savetwo:
	ldi temp,'0' 
	add temp ,digit
	do_lcd_data   temp
 	jmp one
 onedigit:
	ldi temp,' '
	do_lcd_data   temp
	ldi temp,' '
	do_lcd_data   temp
one:
    clr digit
	ldi temp,'0'
	add temp, temp1
	do_lcd_data   temp
	RJMP FINE
fine:
	
	SomeDelay 1000
	
	pop score
	;pop digit
	pop temp
	pop temp1
	;ret
.endmacro
;=================================RESET=====================================
RESET:

CLI
	clearAll
	clr onoff
	clr temp
	clr digit
	clr score
;RESET THE INTERRUPT 0&1
	clr onoff	
	ldi temp,	( (2<<ISC00) | (2<<ISC10) )
	sts EICRA,	temp
	in  temp,	EIMSK
	ori temp,	( (1<<INT0) | (1<<INT1) )
	out EIMSK,	temp
	
;reset led cup IN PATTERN3
	ser temp
	STS DDRL , temp
	STS PORTL , temp
	
	SomeDelay 2500
	
	ldi temp , PATTERN3  
	mov cup , temp
	STS PORTL , temp

;;;RESET lcd
RESET_lcd:
	;out to i/o location for setting output1 or input0
	ldi r16, low(RAMEND)
	out SPL,r16
	ldi r16,high(RAMEND)
	out SPH,r16

	ser r16		;set   
	out DDRF , r16
	out DDRA , r16
	clr r16
	out PORTF , r16
	out PORTA , r16

	do_lcd_command 0b00111000	;2*5*7
	rcall sleep_15ms
	do_lcd_command 0b00111000 ; 2x5x7
	rcall sleep_5ms
	do_lcd_command 0b00111000 ; 2x5x7
	rcall sleep_1ms
	do_lcd_command 0b00111000 ; 2x5x7
	do_lcd_command 0b00111000 ; 2x5x7

RESET_DISPLAY:
	
	SomeDelay 100

	do_lcd_command 0b00001000 ; display off
	do_lcd_command 0b00000001 ; clear display
	do_lcd_command 0b00000110 ; increment, no display shift
	do_lcd_command 0b00001110 ; Cursor on, bar, no blink

	
	ldi temp1,'R'
	do_lcd_data   temp1
	ldi temp1,'E'
	do_lcd_data   temp1
	ldi temp1,'A'
	do_lcd_data   temp1
	ldi temp1,'D'
	do_lcd_data   temp1
	ldi temp1,'Y'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	SomeDelay 100
	DISPLAY_SCORE score
	SomeDelay 100
	mov temp1 , tryagain
	cpi temp1 , 0
	brne gameREADY
;reset keypad
	ldi temp1, PORTFDIR	; PF7:4/PF3:0, out(C3:0)/in(R3:0)
	STS DDRK,  temp1

;reset motor
	ser temp 
	OUT DDRC , temp
	clr temp
	OUT PORTC , temp

pop temp
SEI
;=============jump to main function=============================
;rjmp nextset	
;=================================MAIN=====================================
nextset:
	
	ser temp
	STS DDRL , temp
	;clr temp
	;out PORTC , temp
	STS PORTL , cup  

;RJMP gameREADY
;=================================READY=====================================
gameREADY:
	clr temp
	;jmp DISPLAY_SCORE
	ldi temp , PATTERN1
	cp temp , cup
	breq show
	ldi temp , PATTERN2
	cp temp , cup
	breq show
	ldi temp , PATTERN3
	cp temp , cup
	;breq show
	SomeDelay  100
show:
	STS PORTL , temp 
	;rjmp READY0
	
	push temp
	ser temp 
	READY0:		
		CLI	
		cp temp , onoff	
		breq START
		SEI
		ldi temp1, 0xFF		;!slow down the scan operation 
		delay4:					;!so that the press can be captured
			dec temp1			;!
			brne delay4			;!

	RJMP READY0
;=================================START=====================================
START:	
	pop temp

STARTAGAIN:	
	clr onoff
	
;;;;led
clr temp
STS PORTL , temp 
;motor run
	ser temp 
	OUT PORTC , temp

;;;;;;;;;;LCD START;;;;;;;;;;;
	SomeDelay 500
	do_lcd_command 0b00000001 ; clear display
	do_lcd_command 0b00000110 ; increment, no display shift
	do_lcd_command 0b00001110 ; Cursor on, bar, no blink
	do_lcd_command 0b10000000 ; display from the first line
	ldi temp1,'S'
	do_lcd_data   temp1
	ldi temp1,'T'
	do_lcd_data   temp1
	ldi temp1,'A'
	do_lcd_data   temp1
	ldi temp1,'R'
	do_lcd_data   temp1
	ldi temp1,'T'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	
	DISPLAY_SCORE score

	SomeDelay 1000
	SomeDelay  1000
	
;;;;;;;;;;LED DIMMED;;;;;;;;;;
	SetPWMOutput 0 , 0x2A
	ldi temp , (1<<CS50)
	sts TCCR5B , temp
	ldi temp , (1<<WGM50)| (1<<COM5A1) | (1<<COM5B1) | (1<<COM5C1)
	sts TCCR5A , temp
	
	push temp
	ser temp 
START1:	
	CLI
	cp temp , onoff	
	breq STOP
	SEI
	ldi temp1, 0xFF		;!slow down the scan operation 
delay5:					;!so that the press can be captured
	dec temp1			;!
	brne delay5			;!
JMP START1
;=================================STOP=====================================
STOP:
	pop temp
	clr onoff
	SomeDelay 500
	
;;;;lcd
;;;;;;;;;;LCD GUESS;;;;;;;;;;;
	do_lcd_command 0b00000001 ; clear display

	ldi temp1,'G'
	do_lcd_data   temp1
	ldi temp1,'U'
	do_lcd_data   temp1
	ldi temp1,'E'
	do_lcd_data   temp1
	ldi temp1,'S'
	do_lcd_data   temp1
	ldi temp1,'S'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	ldi temp1,'.'
	do_lcd_data   temp1
	
	DISPLAY_SCORE score
	SomeDelay 1000
	SomeDelay  1000
	
;;;MOTOR STOP
	CLR temp 
	OUT PORTC , temp
;;;LED REMAIN DIM
;=================================GUESS=====================================
GUESS:

push temp
;===KEYPAD===
;+++++preparing the keypad scanning
keypad:
	ldi cmask, INITCOLMASK  ;initial column mask
	clr col                 ;initial column
				
colloop:
	cpi col, 4			;column loop:4 times as a loop, because we just need columns 0 1 2 3
	breq keypad			;if all keys are scanned, repeat.
	STS PORTK, cmask	;otherwise,scan a column

	ldi temp1, 0xFF		;!slow down the scan operation 
delay3:					;!so that the press can be captured
	dec temp1			;!
	brne delay3			;!
 
	lds temp1, PINK 	;read PORTL from pinL register
	andi temp1,ROWMASK  ;get the kkeypad output value
	cpi temp1,0xF		;check if any row is low
	breq nextcol
							;if yes,find which row is low
	ldi rmask,INITROWMASK	;initialize for row check
	clr row					;initialize row for preparing row scanning
rowloop:
	cpi row,4			;rowloop:  4 times as a loop  
	breq nextcol		;the row scan is over
	mov temp,temp1     ;temp2 will be changed but temp1 cannot be changed
	and temp,rmask		;check un-masked bit
	breq convert		;if bit is clear,the key is pressed
	inc row				;else move to the next row
	lsl rmask
	jmp rowloop

nextcol:				;if row scan is over
	lsl cmask
	inc col				; increase column value
	jmp colloop			;go to the next column

convert:
	
	SomeDelay 1000
	
	cpi col, 3					; if column is 3 we have a letter
	breq keypad
		
	cpi row,0		;if the key is in row.3
	breq row0    ;we have a symbol or 0
	rjmp keypad
row0:
	
	clr temp1
	add temp1,col	;temp1 = row * 3 + col ?add the column address to get the value
	subi temp1, - 1

	mov temp , temp1
	cpi temp1 , 1
	breq eq1
	cpi temp1 , 2
	breq eq2
	cpi temp1 , 3
	breq eq3

	eq1:
		ldi temp1 , 0b00001000 ;0b00000001
		jmp next
	eq2:
		ldi temp1 , 0b00010000 ; 0b00000010
		jmp next
	eq3:
		ldi temp1 , 0b00100000 ;0b00000100
		jmp next
next:

	clr clean  
	sts TCCR5B , clean
	clr clean  
	sts TCCR5A , clean
	
	push temp1
	do_lcd_command 0b00000001 ; clear display

	ldi temp1 , 'S'
	do_lcd_data   temp1
	ldi temp1 , 'E'
	do_lcd_data   temp1
	ldi temp1 , 'L'
	do_lcd_data   temp1
	ldi temp1 , 'E'
	do_lcd_data   temp1
	ldi temp1 , 'C'
	do_lcd_data   temp1
	ldi temp1 , 'T'
	do_lcd_data   temp1
	ldi temp1 , ':'
	do_lcd_data   temp1
	ldi temp1 , ' '
	do_lcd_data   temp1
	
	clr temp1
	ldi temp1 , '0'
	add temp1 , temp
	do_lcd_data   temp1
	pop temp1
	DISPLAY_SCORE score

	STS PORTL , temp1
	SomeDelay 1000
	SomeDelay 1000	
	SomeDelay  1000
	SomeDelay  1000
	SomeDelay  1000
	SomeDelay  1000
	
pop temp
;=================================CHECK=====================================
CHECK:
	cp temp1 , cup
	brne inco
	nop
	rjmp CORRECT
inco:
	rjmp INCORRECT

CORRECT:
	do_lcd_command 0b00000001 ; clear display

	ldi temp,'C'
	do_lcd_data   temp
	ldi temp,'O'
	do_lcd_data   temp
	ldi temp,'R'
	do_lcd_data   temp
	ldi temp,'R'
	do_lcd_data   temp
	ldi temp,'E'
	do_lcd_data   temp
	ldi temp,'C'
	do_lcd_data   temp
	ldi temp,'T'
	do_lcd_data   temp
	ldi temp,':'
	do_lcd_data   temp
	ldi temp,')'
	do_lcd_data   temp

	subi score , -1
	DISPLAY_SCORE score
	 
	STS PORTL , cup
	SomeDelay 1000
	push temp1
	mov temp1 , cup
	ldi temp , 0b10000111 
	add temp , temp1

	STS PORTL , temp
	pop temp1
	SomeDelay  1000
	
	STS PORTL , cup 
	SomeDelay  1000
	 
	STS PORTL , temp
	SomeDelay  1000
	
	STS PORTL , cup
	SomeDelay  1000

	STS PORTL , temp
	SomeDelay  1000
	
	STS PORTL , cup
	SomeDelay  1000
	clr onoff
	inc tryagain
	JMP RESET_DISPLAY

INCORRECT:
	do_lcd_command 0b00000001 ; clear display

	ldi temp,'I'
	do_lcd_data   temp
	ldi temp,'N'
	do_lcd_data   temp
	ldi temp,'C'
	do_lcd_data   temp
	ldi temp,'O'
	do_lcd_data   temp
	ldi temp,'R'
	do_lcd_data   temp
	ldi temp,'R'
	do_lcd_data   temp
	ldi temp,'E'
	do_lcd_data   temp
	ldi temp,'C'
	do_lcd_data   temp
	ldi temp,'T'
	do_lcd_data   temp
	ldi temp,':'
	do_lcd_data   temp
	ldi temp,'('
	do_lcd_data   temp
	 
	STS PORTL , cup 
	SomeDelay 1000
	SomeDelay 1000
	
	
	ldi temp , 0b00000001
	cp score , temp
	brlo AGAIN
	nop

	subi score , 1
		
	ldi temp , 0b00000001
	cp score , temp
	brlo AGAIN
	nop
	clr onoff
	inc tryagain
	JMP RESET_DISPLAY
AGAIN:
	clr score
	clr onoff
	JMP STARTAGAIN

;=================================END=====================================
END:
JMP END
;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;







	
	

	
	
	



 

	


