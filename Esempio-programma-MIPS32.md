### Prove MIPS32

  .global _start
	
  _start:	
		add $s0, $zero, 4  # imposto il registro s0 a 4

		add $s1, $zero, 4  # imposto il registro s1 a 4

		add $s2, $s0, $s1  # pongo in s2 il risultato della somma tra s0 ed s1

		sub $s3, $s2, $s1  # pongo in s3 il risultato della sottrazione tra s2 ed s1

		mult $s3, $s0		# faccio la moltiplicazione tra s3 e s0

		mflo $s4  			# sposto il risultato della moltiplicazione presente in lo in s4

		add $s6, $zero, $s1 # copio s1 in s6

		div $s6, $s4		# divido s6 per s4

		mfhi $s5 			# muovo il valore della divisione presente nel registro hi in s5