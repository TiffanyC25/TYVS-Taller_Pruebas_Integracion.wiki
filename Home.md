# Taller de Pruebas de Integración y Sistema

## Inicio
Sistema de registro de votantes (Registraduría). Entrega individual: Tiffany Cardona.

## Tipos de pruebas
- **Integración (H2):** RegistryIT — valida Registry + RegistryRepository con base de datos real en memoria.
- **Mocks (Mockito):** RegistryWithMockTest — aísla Registry simulando el repositorio.
- **Sistema (HTTP):** RegistryControllerIT — valida el endpoint POST /register de punta a punta.

## Arquitectura limpia
domain → application → infrastructure → delivery (REST), siguiendo puertos y adaptadores.

## Resultados
Cobertura medida con JaCoCo, reporte disponible en target/site/jacoco-it/index.html tras ejecutar `mvn verify`.
Pruebas de Testcontainers y Pact quedaron marcadas como Skipped por falta de Docker en el entorno de desarrollo, no como fallidas.

## Conclusiones técnicas
Las pruebas con H2 y mocks responden preguntas distintas: los mocks verifican que el caso de uso colabora correctamente, mientras que H2 verifica que los datos realmente persisten. Ambas son necesarias.