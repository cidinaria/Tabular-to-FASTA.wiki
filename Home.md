from Bio import SeqIO

records = SeqIO.parse("arquivo.tab", "tab")
count = SeqIO.write(records, "arquivo.fasta", "fasta")
print("Converted %i records" % count)
