# Manual de Usuario - PracBar
## Portada
* Versión: 1.0.0
* Fecha: 24 de mayo de 2024
* Desarrollado por: Alex
* Contacto: Alex.telmo@gmail.com

```
class _HomeState extends State<Home> {
  String? lang;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(lang ?? 'Sin idioma'),
            const SizedBox(height: 12),
            ElevatedButton(
              child: const Text('Elegir idioma'),
              onPressed: () async {
                final r = await Navigator.push<String>(
                  context,
                  MaterialPageRoute(builder: (_) => const Lang()),
                );
                if (!mounted) return;
                setState(() => lang = r);
              },
            ),
          ],
        ),
      ),
    );
  }
}
```