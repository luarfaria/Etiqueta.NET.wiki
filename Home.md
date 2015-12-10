**Welcome to the Etiqueta.NET wiki!**

Etiqueta.NET is a library to generate labels homologated by correios, export it and print to send packages.

To use this library to generate labels is necessary to have a contract with correios to use send-type PAC or SEDEX. Is necessary send post card, origin agency and administrative code. To use letter send-type is not necessary have a correios contract.

# Quick Start
The basic steps to getting labels are:

1. Instantiate the CorreiosLabel class, the constructor need a few parameters that will be used to print header label.
2. Generate label using Generate Method.
3. Export label using ExportPDF Method.