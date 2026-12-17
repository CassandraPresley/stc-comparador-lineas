<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

interface PuntoEntorno {
  nombre: string
  categoria: 'Turismo' | 'Entretenimiento' | 'Cultura'
  estacionCercana: string
}

interface LineaMetro {
  id: string
  numero: string
  nombre: string
  terminales: string
  color: string
  textoClaro: boolean
  longitudKm: string
  tipoEje: string
  conexionesDirectasCon: Record<string, string[]>
  correspondencias: string[]
  otrosTransportes: string[]
  estacionesClave: string[]
  entorno: PuntoEntorno[]
  resumen: string
}

const lineas: LineaMetro[] = [
  {
    id: 'l1',
    numero: '1',
    nombre: 'Línea 1',
    terminales: 'Observatorio — Pantitlán',
    color: '#f04e98',
    textoClaro: true,
    longitudKm: '16.65 km',
    tipoEje: 'Eje Poniente–Oriente',
    conexionesDirectasCon: {
      l3: ['Balderas'],
      l4: ['Candelaria'],
      l5: ['Pantitlán'],
      l7: ['Tacubaya'],
      l8: ['Salto del Agua'],
      l9: ['Tacubaya', 'Pantitlán'],
      la: ['Pantitlán'],
      lb: ['San Lázaro']
    },
    correspondencias: ['Línea 3', 'Línea 4', 'Línea 5', 'Línea 7', 'Línea 8', 'Línea 9', 'Línea A', 'Línea B'],
    otrosTransportes: ['Metrobús L1 / L2 / L4', 'CETRAM Observatorio', 'CETRAM Tacubaya', 'CETRAM Pantitlán'],
    estacionesClave: ['Observatorio', 'Tacubaya', 'Chapultepec', 'Balderas', 'Salto del Agua', 'Pino Suárez', 'Candelaria', 'San Lázaro', 'Pantitlán'],
    entorno: [
      { nombre: 'Bosque de Chapultepec', categoria: 'Turismo', estacionCercana: 'Chapultepec' },
      { nombre: 'Zona Rosa & corredores culturales', categoria: 'Entretenimiento', estacionCercana: 'Insurgentes / Sevilla' },
      { nombre: 'Centro Histórico & Museo de la Ciudad', categoria: 'Cultura', estacionCercana: 'Pino Suárez' }
    ],
    resumen: 'Eje histórico poniente-oriente con alta densidad de enlaces metropolitanos, corredores culturales y nodos de transporte.'
  },
  {
    id: 'l2',
    numero: '2',
    nombre: 'Línea 2',
    terminales: 'Cuatro Caminos — Tasqueña',
    color: '#005eb8',
    textoClaro: true,
    longitudKm: '20.71 km',
    tipoEje: 'Corredor Centro–Sur',
    conexionesDirectasCon: {
      l3: ['Hidalgo'],
      l7: ['Tacuba'],
      l8: ['Bellas Artes'],
      l12: ['Ermita']
    },
    correspondencias: ['Línea 3', 'Línea 7', 'Línea 8', 'Línea 12'],
    otrosTransportes: ['Tren Ligero (Tasqueña)', 'Metrobús L3 / L4 / L7', 'CETRAM Cuatro Caminos', 'CETRAM Tasqueña'],
    estacionesClave: ['Cuatro Caminos', 'Tacuba', 'Hidalgo', 'Bellas Artes', 'Zócalo / Tenochtitlan', 'Pino Suárez', 'Chabacano', 'Ermita', 'Tasqueña'],
    entorno: [
      { nombre: 'Palacio de Bellas Artes & Alameda', categoria: 'Cultura', estacionCercana: 'Bellas Artes' },
      { nombre: 'Zócalo & Templo Mayor', categoria: 'Turismo', estacionCercana: 'Zócalo / Tenochtitlan' },
      { nombre: 'Corredor sur hacia Coyoacán / Xochimilco', categoria: 'Entretenimiento', estacionCercana: 'Tasqueña' }
    ],
    resumen: 'Corredor clásico norponiente-sur que enlaza el Centro Histórico, recintos artísticos y el Tren Ligero.'
  },
  {
    id: 'l3',
    numero: '3',
    nombre: 'Línea 3',
    terminales: 'Indios Verdes — Universidad',
    color: '#af9800',
    textoClaro: true,
    longitudKm: '21.28 km',
    tipoEje: 'Troncal Norte–Sur',
    conexionesDirectasCon: {
      l1: ['Balderas'],
      l2: ['Hidalgo'],
      l4: ['Morelos'],
      l5: ['La Raza'],
      l6: ['Deportivo 18 de Marzo'],
      l7: ['Centro Médico'],
      l8: ['Guerrero'],
      l9: ['Centro Médico'],
      l12: ['Zapata']
    },
    correspondencias: ['Línea 1', 'Línea 2', 'Línea 4', 'Línea 5', 'Línea 6', 'Línea 7', 'Línea 8', 'Línea 9', 'Línea 12'],
    otrosTransportes: ['Cablebús L1 (Indios Verdes)', 'Metrobús L1 / L3 / L7', 'CETRAM Indios Verdes', 'CETRAM Universidad'],
    estacionesClave: ['Indios Verdes', 'Deportivo 18 de Marzo', 'La Raza', 'Guerrero', 'Hidalgo', 'Balderas', 'Centro Médico', 'Zapata', 'Universidad'],
    entorno: [
      { nombre: 'Ciudad Universitaria & espacios culturales', categoria: 'Cultura', estacionCercana: 'Universidad' },
      { nombre: 'Corredor Juárez & Centro', categoria: 'Entretenimiento', estacionCercana: 'Hidalgo' },
      { nombre: 'Basílica / zona norte (vía enlace)', categoria: 'Turismo', estacionCercana: 'Deportivo 18 de Marzo' }
    ],
    resumen: 'Eje norte-sur troncal con gran amplitud de correspondencias, acceso a Cablebús y conexión hacia el sur universitario.'
  },
  {
    id: 'l4',
    numero: '4',
    nombre: 'Línea 4',
    terminales: 'Martín Carrera — Santa Anita',
    color: '#6badd3',
    textoClaro: false,
    longitudKm: '9.36 km',
    tipoEje: 'Corredor Oriente',
    conexionesDirectasCon: {
      l1: ['Candelaria'],
      l3: ['Morelos'],
      l5: ['Consulado'],
      l6: ['Martín Carrera'],
      l8: ['Santa Anita'],
      l9: ['Jamaica'],
      lb: ['Morelos']
    },
    correspondencias: ['Línea 1', 'Línea 3', 'Línea 5', 'Línea 6', 'Línea 8', 'Línea 9', 'Línea B'],
    otrosTransportes: ['Metrobús L4 / L5 / L6', 'Trolebús corredores oriente', 'CETRAM Martín Carrera'],
    estacionesClave: ['Martín Carrera', 'Consulado', 'Morelos', 'Candelaria', 'Fray Servando', 'Jamaica', 'Santa Anita'],
    entorno: [
      { nombre: 'Mercado de Jamaica & flores', categoria: 'Turismo', estacionCercana: 'Jamaica' },
      { nombre: 'Entorno de La Merced & barrios históricos', categoria: 'Cultura', estacionCercana: 'Candelaria / Morelos' },
      { nombre: 'Corredores comerciales del oriente', categoria: 'Entretenimiento', estacionCercana: 'Fray Servando' }
    ],
    resumen: 'Corredor norte-sur ágil por el oriente de la ciudad, ideal para conectar mercados tradicionales y ejes transversales.'
  },
  {
    id: 'l5',
    numero: '5',
    nombre: 'Línea 5',
    terminales: 'Politécnico — Pantitlán',
    color: '#ffd100',
    textoClaro: false,
    longitudKm: '14.44 km',
    tipoEje: 'Diagonal Norte–Oriente',
    conexionesDirectasCon: {
      l1: ['Pantitlán'],
      l3: ['La Raza'],
      l4: ['Consulado'],
      l6: ['Instituto del Petróleo'],
      l8: ['Santa Anita'],
      l9: ['Pantitlán'],
      la: ['Pantitlán'],
      lb: ['Oceanía']
    },
    correspondencias: ['Línea 1', 'Línea 3', 'Línea 4', 'Línea 6', 'Línea 8', 'Línea 9', 'Línea A', 'Línea B'],
    otrosTransportes: ['Metrobús L1 / L5 / L6', 'Acceso cercano a AICM (Terminal Aérea)', 'CETRAM Pantitlán'],
    estacionesClave: ['Politécnico', 'Instituto del Petróleo', 'La Raza', 'Consulado', 'Oceanía', 'Terminal Aérea', 'Pantitlán'],
    entorno: [
      { nombre: 'Campus Politécnico & planetario', categoria: 'Cultura', estacionCercana: 'Politécnico' },
      { nombre: 'Conexión aeroportuaria', categoria: 'Turismo', estacionCercana: 'Terminal Aérea' },
      { nombre: 'Foros y zonas de eventos al oriente', categoria: 'Entretenimiento', estacionCercana: 'Pantitlán' }
    ],
    resumen: 'Trazo diagonal norte-oriente que enlaza zonas académicas, acceso aéreo y grandes centros de transferencia.'
  },
  {
    id: 'l6',
    numero: '6',
    nombre: 'Línea 6',
    terminales: 'El Rosario — Martín Carrera',
    color: '#ed1c24',
    textoClaro: true,
    longitudKm: '11.43 km',
    tipoEje: 'Transversal Norte',
    conexionesDirectasCon: {
      l3: ['Deportivo 18 de Marzo'],
      l4: ['Martín Carrera'],
      l5: ['Instituto del Petróleo'],
      l7: ['El Rosario']
    },
    correspondencias: ['Línea 3', 'Línea 4', 'Línea 5', 'Línea 7'],
    otrosTransportes: ['Cablebús L2 (El Rosario)', 'Metrobús L6', 'CETRAM El Rosario', 'CETRAM Martín Carrera'],
    estacionesClave: ['El Rosario', 'Ferrería / Arena Ciudad de México', 'Instituto del Petróleo', 'Lindavista', 'Deportivo 18 de Marzo', 'Martín Carrera'],
    entorno: [
      { nombre: 'Arena CDMX & espectáculos', categoria: 'Entretenimiento', estacionCercana: 'Ferrería / Arena Ciudad de México' },
      { nombre: 'Corredor Lindavista & gastronomía local', categoria: 'Entretenimiento', estacionCercana: 'Lindavista' },
      { nombre: 'Conexión hacia Sierra de Guadalupe', categoria: 'Turismo', estacionCercana: 'El Rosario' }
    ],
    resumen: 'Eje transversal norte que conecta espectáculos, zonas residenciales y enlaces con Cablebús y Metrobús.'
  },
  {
    id: 'l7',
    numero: '7',
    nombre: 'Línea 7',
    terminales: 'El Rosario — Barranca del Muerto',
    color: '#f58220',
    textoClaro: true,
    longitudKm: '17.01 km',
    tipoEje: 'Corredor Poniente–Sur',
    conexionesDirectasCon: {
      l1: ['Tacubaya'],
      l2: ['Tacuba'],
      l3: ['Centro Médico'],
      l6: ['El Rosario'],
      l9: ['Tacubaya'],
      l12: ['Mixcoac']
    },
    correspondencias: ['Línea 1', 'Línea 2', 'Línea 3', 'Línea 6', 'Línea 9', 'Línea 12'],
    otrosTransportes: ['Metrobús L7 (Paseo de la Reforma)', 'Cablebús L2 (El Rosario)', 'CETRAM Barranca del Muerto'],
    estacionesClave: ['El Rosario', 'Camarones', 'Tacuba', 'Tacubaya', 'San Pedro de los Pinos', 'Mixcoac', 'Barranca del Muerto'],
    entorno: [
      { nombre: 'Paseo de la Reforma & museos (vía enlace)', categoria: 'Turismo', estacionCercana: 'Tacubaya / Auditorio' },
      { nombre: 'Corredor San Ángel & surponiente', categoria: 'Entretenimiento', estacionCercana: 'Barranca del Muerto' },
      { nombre: 'Espacios culturales del poniente', categoria: 'Cultura', estacionCercana: 'Mixcoac' }
    ],
    resumen: 'Corredor poniente-suroeste de estaciones profundas con gran conexión hacia el poniente y sur de la ciudad.'
  },
  {
    id: 'l8',
    numero: '8',
    nombre: 'Línea 8',
    terminales: 'Garibaldi / Lagunilla — Constitución de 1917',
    color: '#009a44',
    textoClaro: true,
    longitudKm: '17.68 km',
    tipoEje: 'Eje Centro–Sureste',
    conexionesDirectasCon: {
      l1: ['Salto del Agua'],
      l2: ['Bellas Artes'],
      l3: ['Guerrero'],
      l4: ['Santa Anita'],
      l5: ['Santa Anita'],
      l9: ['Chabacano'],
      l12: ['Atlalilco']
    },
    correspondencias: ['Línea 1', 'Línea 2', 'Línea 3', 'Línea 4', 'Línea 5', 'Línea 9', 'Línea 12'],
    otrosTransportes: ['Cablebús L2 (Constitución de 1917)', 'Trolebús Elevado', 'Metrobús L4', 'CETRAM Constitución de 1917'],
    estacionesClave: ['Garibaldi / Lagunilla', 'Bellas Artes', 'Salto del Agua', 'Obrera', 'Chabacano', 'Santa Anita', 'Atlalilco', 'Constitución de 1917'],
    entorno: [
      { nombre: 'Plaza Garibaldi, mariachi & gastronomía', categoria: 'Entretenimiento', estacionCercana: 'Garibaldi / Lagunilla' },
      { nombre: 'Parque Utopía / Iztapalapa & Cablebús', categoria: 'Turismo', estacionCercana: 'Constitución de 1917' },
      { nombre: 'Corredor cultural del Centro Histórico', categoria: 'Cultura', estacionCercana: 'Bellas Artes' }
    ],
    resumen: 'Eje centro-sureste que une tradición musical en Garibaldi, el Centro y el oriente con Cablebús y Trolebús.'
  },
  {
    id: 'l9',
    numero: '9',
    nombre: 'Línea 9',
    terminales: 'Tacubaya — Pantitlán',
    color: '#5c2c16',
    textoClaro: true,
    longitudKm: '13.03 km',
    tipoEje: 'Corredor Sur Poniente–Oriente',
    conexionesDirectasCon: {
      l1: ['Tacubaya', 'Pantitlán'],
      l2: ['Chabacano'],
      l3: ['Centro Médico'],
      l4: ['Jamaica'],
      l5: ['Pantitlán'],
      l7: ['Tacubaya'],
      l8: ['Chabacano'],
      la: ['Pantitlán'],
      lb: ['Jamaica']
    },
    correspondencias: ['Línea 1', 'Línea 2', 'Línea 3', 'Línea 4', 'Línea 5', 'Línea 7', 'Línea 8', 'Línea A', 'Línea B'],
    otrosTransportes: ['Metrobús L2 / L4 / L9', 'Recintos deportivos oriente', 'CETRAM Tacubaya / Pantitlán'],
    estacionesClave: ['Tacubaya', 'Chilpancingo', 'Centro Médico', 'Chabacano', 'Jamaica', 'Velódromo', 'Ciudad Deportiva', 'Pantitlán'],
    entorno: [
      { nombre: 'Ciudad Deportiva, conciertos & estadios', categoria: 'Entretenimiento', estacionCercana: 'Ciudad Deportiva / Velódromo' },
      { nombre: 'Condesa / Roma sur & cafés', categoria: 'Entretenimiento', estacionCercana: 'Chilpancingo' },
      { nombre: 'Corredor médico y cultural sur', categoria: 'Cultura', estacionCercana: 'Centro Médico' }
    ],
    resumen: 'Corredor paralelo al sur del centro con acceso directo a recintos deportivos, conciertos y zonas de encuentro.'
  },
  {
    id: 'la',
    numero: 'A',
    nombre: 'Línea A',
    terminales: 'Pantitlán — La Paz',
    color: '#9b26b6',
    textoClaro: true,
    longitudKm: '14.89 km',
    tipoEje: 'Enlace Metropolitano Oriente',
    conexionesDirectasCon: {
      l1: ['Pantitlán'],
      l5: ['Pantitlán'],
      l9: ['Pantitlán']
    },
    correspondencias: ['Línea 1', 'Línea 5', 'Línea 9'],
    otrosTransportes: ['Trolebús / rutas metropolitanas Zaragoza', 'CETRAM Pantitlán', 'CETRAM Santa Marta'],
    estacionesClave: ['Pantitlán', 'Agrícola Oriental', 'Canal de San Juan', 'Guelatao', 'Santa Marta', 'Los Reyes', 'La Paz'],
    entorno: [
      { nombre: 'Corredor Zaragoza & parques metropolitanos', categoria: 'Turismo', estacionCercana: 'Guelatao / Santa Marta' },
      { nombre: 'Comercio y vida barrial oriente', categoria: 'Entretenimiento', estacionCercana: 'Canal de San Juan' },
      { nombre: 'Casas de cultura de la zona oriente', categoria: 'Cultura', estacionCercana: 'Agrícola Oriental' }
    ],
    resumen: 'Enlace metropolitano sobre la Calzada Ignacio Zaragoza que conecta la red principal con el oriente y La Paz.'
  },
  {
    id: 'lb',
    numero: 'B',
    nombre: 'Línea B',
    terminales: 'Buenavista — Ciudad Azteca',
    color: '#8a8d8f',
    textoClaro: true,
    longitudKm: '20.27 km',
    tipoEje: 'Enlace Norte–Nororiente',
    conexionesDirectasCon: {
      l1: ['San Lázaro'],
      l3: ['Guerrero'],
      l4: ['Morelos'],
      l5: ['Oceanía'],
      l9: ['Jamaica']
    },
    correspondencias: ['Línea 1', 'Línea 3', 'Línea 4', 'Línea 5', 'Línea 9'],
    otrosTransportes: ['Tren Suburbano (Buenavista)', 'Metrobús L1 / L3 / L4', 'CETRAM Buenavista', 'CETRAM Ciudad Azteca'],
    estacionesClave: ['Buenavista', 'Guerrero', 'Garibaldi / Lagunilla', 'Morelos', 'Oceanía', 'Ecatepec', 'Ciudad Azteca'],
    entorno: [
      { nombre: 'Biblioteca Vasconcelos & foro Buenavista', categoria: 'Cultura', estacionCercana: 'Buenavista' },
      { nombre: 'Plaza Garibaldi & centro cultural', categoria: 'Entretenimiento', estacionCercana: 'Garibaldi / Lagunilla' },
      { nombre: 'Corredores metropolitanos nororiente', categoria: 'Turismo', estacionCercana: 'Ciudad Azteca' }
    ],
    resumen: 'Conexión norte-nororiente clave por su enlace con el Tren Suburbano en Buenavista y recintos culturales.'
  },
  {
    id: 'l12',
    numero: '12',
    nombre: 'Línea 12',
    terminales: 'Mixcoac — Tláhuac',
    color: '#b59410',
    textoClaro: true,
    longitudKm: '23.72 km',
    tipoEje: 'Corredor Sur–Oriente',
    conexionesDirectasCon: {
      l2: ['Ermita'],
      l3: ['Zapata'],
      l7: ['Mixcoac'],
      l8: ['Atlalilco']
    },
    correspondencias: ['Línea 2', 'Línea 3', 'Línea 7', 'Línea 8'],
    otrosTransportes: ['Metrobús L1 / L5', 'Trolebús corredores sur-oriente', 'CETRAM Mixcoac', 'CETRAM Tláhuac'],
    estacionesClave: ['Mixcoac', 'Insurgentes Sur', 'Hospital 20 de Noviembre', 'Zapata', 'Ermita', 'Atlalilco', 'Periférico Oriente', 'Tláhuac'],
    entorno: [
      { nombre: 'Corredor Insurgentes Sur, teatros y cafés', categoria: 'Entretenimiento', estacionCercana: 'Insurgentes Sur' },
      { nombre: 'Zona de Mixcoac & plazas culturales', categoria: 'Cultura', estacionCercana: 'Mixcoac' },
      { nombre: 'Entorno lacustre y tradiciones de Tláhuac', categoria: 'Turismo', estacionCercana: 'Tláhuac' }
    ],
    resumen: 'Corredor sur-oriente de gran extensión que enlaza zonas de ocio, avenidas troncales y el extremo suroriente.'
  }
]

type ClimaEscenario = 'soleado' | 'nublado' | 'lluvia_ligera' | 'alerta_lluvia'

const climaConfig: Record<
  ClimaEscenario,
  { etiqueta: string; icono: string; temp: string; aviso: string; acento: string }
> = {
  soleado: {
    etiqueta: 'Soleado / Templado',
    icono: '☀',
    temp: '22°C',
    aviso: 'Condiciones favorables para traslados a pie, caminatas turísticas y trasbordos abiertos.',
    acento: '#0ea5e9'
  },
  nublado: {
    etiqueta: 'Nublado / Fresco',
    icono: '☁',
    temp: '17°C',
    aviso: 'Ambiente agradable en red; lleva suéter ligero si sales de estaciones elevadas o al aire libre.',
    acento: '#6366f1'
  },
  lluvia_ligera: {
    etiqueta: 'Lluvia ligera',
    icono: '🌦',
    temp: '14°C',
    aviso: 'Pavimento húmedo en accesos y CETRAM: considera margen extra en salidas y transbordos.',
    acento: '#0284c7'
  },
  alerta_lluvia: {
    etiqueta: 'Lluvia moderada / Rachas',
    icono: '⛈',
    temp: '13°C',
    aviso: 'Precaución en tramos superficiales, puentes y correspondencias al exterior; planea con anticipación.',
    acento: '#f59e0b'
  }
}

const horaActual = ref<string>('')
const fechaActual = ref<string>('')
let timerId: ReturnType<typeof setInterval> | null = null

function actualizarReloj() {
  const ahora = new Date()
  horaActual.value = new Intl.DateTimeFormat('es-MX', {
    timeZone: 'America/Mexico_City',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit',
    hour12: true
  }).format(ahora)

  fechaActual.value = new Intl.DateTimeFormat('es-MX', {
    timeZone: 'America/Mexico_City',
    weekday: 'long',
    day: 'numeric',
    month: 'short',
    year: 'numeric'
  }).format(ahora)
}

const franjaOperativa = computed(() => {
  const horaMx = Number(
    new Intl.DateTimeFormat('en-US', {
      timeZone: 'America/Mexico_City',
      hour: '2-digit',
      hour12: false
    }).format(new Date())
  )
  if (horaMx >= 5 && horaMx < 10) return 'Pico Mañana · Alta afluencia'
  if (horaMx >= 10 && horaMx < 17) return 'Jornada Diurna · Flujo continuo'
  if (horaMx >= 17 && horaMx < 21) return 'Pico Vespertino · Alta afluencia'
  return 'Horario Nocturno / Cierre · Precaución'
})

onMounted(() => {
  actualizarReloj()
  timerId = setInterval(actualizarReloj, 1000)
})

onUnmounted(() => {
  if (timerId) clearInterval(timerId)
})

const modoTresColumnas = ref<boolean>(false)
const izquierdaId = ref<string>('l2')
const centralId = ref<string>('l8')
const derechaId = ref<string>('l3')
const filtroTexto = ref<string>('')
const filtroCategoria = ref<'Todas' | 'Turismo' | 'Entretenimiento' | 'Cultura'>('Todas')
const climaSeleccionado = ref<ClimaEscenario>('soleado')
const modoOscuro = ref<boolean>(false)
const copiado = ref<boolean>(false)

const lineaIzquierda = computed(() => lineas.find((l) => l.id === izquierdaId.value) || lineas[1])
const lineaCentral = computed(() => lineas.find((l) => l.id === centralId.value) || lineas[7])
const lineaDerecha = computed(() => lineas.find((l) => l.id === derechaId.value) || lineas[2])

const lineasActivas = computed(() => {
  return modoTresColumnas.value
    ? [lineaIzquierda.value, lineaCentral.value, lineaDerecha.value]
    : [lineaIzquierda.value, lineaDerecha.value]
})

const climaActual = computed(() => climaConfig[climaSeleccionado.value])

const enlacesCompartidos = computed(() => {
  const listas = lineasActivas.value.map((l) => new Set(l.correspondencias))
  const primera = lineasActivas.value[0]?.correspondencias || []
  return primera.filter((corr) => listas.slice(1).every((s) => s.has(corr)))
})

const puentesDirectos = computed(() => {
  const pares: { de: string; a: string; estaciones: string[] }[] = []
  const arr = lineasActivas.value
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      const a = arr[i]
      const b = arr[j]
      const est = a.conexionesDirectasCon[b.id] || b.conexionesDirectasCon[a.id] || []
      pares.push({ de: a.nombre, a: b.nombre, estaciones: est })
    }
  }
  return pares
})

function estacionesFiltradas(linea: LineaMetro) {
  const q = filtroTexto.value.trim().toLowerCase()
  if (!q) return linea.estacionesClave
  return linea.estacionesClave.filter((e) => e.toLowerCase().includes(q))
}

function entornoFiltrado(linea: LineaMetro) {
  const q = filtroTexto.value.trim().toLowerCase()
  return linea.entorno.filter((item) => {
    const pasaCategoria = filtroCategoria.value === 'Todas' || item.categoria === filtroCategoria.value
    const pasaTexto =
      !q ||
      item.nombre.toLowerCase().includes(q) ||
      item.estacionCercana.toLowerCase().includes(q) ||
      item.categoria.toLowerCase().includes(q)
    return pasaCategoria && pasaTexto
  })
}

function rotarColumnas() {
  if (modoTresColumnas.value) {
    const a = izquierdaId.value
    const b = centralId.value
    const c = derechaId.value
    izquierdaId.value = b
    centralId.value = c
    derechaId.value = a
  } else {
    const tmp = izquierdaId.value
    izquierdaId.value = derechaId.value
    derechaId.value = tmp
  }
}

function aplicarPreset(a: string, b: string, c = 'l8') {
  izquierdaId.value = a
  derechaId.value = b
  centralId.value = c
}

function generarTextoReporte() {
  const encabezadoLineas = lineasActivas.value
    .map(
      (l) =>
        `- ${l.nombre}: ${l.terminales} (${l.longitudKm} · ${l.tipoEje}) | Otros transportes: ${l.otrosTransportes.join(', ')}`
    )
    .join('\n')

  const puentes = puentesDirectos.value
    .map((p) =>
      p.estaciones.length
        ? `- ${p.de} ↔ ${p.a}: enlace directo en ${p.estaciones.join(', ')}`
        : `- ${p.de} ↔ ${p.a}: sin enlace directo entre sí`
    )
    .join('\n')

  const lugares = lineasActivas.value
    .map(
      (l) =>
        `- ${l.nombre}: ${l.entorno.map((e) => `${e.nombre} [${e.categoria} · ${e.estacionCercana}]`).join('; ')}`
    )
    .join('\n')

  return [
    `# Central Visual STC Metro CDMX (${lineasActivas.value.map((l) => l.nombre).join(' vs ')})`,
    `Fecha y hora CDMX: ${fechaActual.value} · ${horaActual.value} (${franjaOperativa.value})`,
    `Clima escenario: ${climaActual.value.etiqueta} (${climaActual.value.temp}) — ${climaActual.value.aviso}`,
    '',
    '## Líneas y conexiones de transporte',
    encabezadoLineas,
    '',
    '## Enlaces directos entre columnas',
    puentes,
    '',
    '## Turismo, cultura y entretenimiento',
    lugares,
    '',
    `## Correspondencias compartidas (${enlacesCompartidos.value.length})`,
    enlacesCompartidos.value.join(', ') || 'Ninguna en común'
  ].join('\n')
}

async function copiarResumen() {
  try {
    await navigator.clipboard.writeText(generarTextoReporte())
    copiado.value = true
    setTimeout(() => {
      copiado.value = false
    }, 1800)
  } catch {
    copiado.value = false
  }
}

function descargarReporte() {
  const blob = new Blob([generarTextoReporte()], { type: 'text/markdown;charset=utf-8' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = `central-stc-${lineasActivas.value.map((l) => l.id).join('-')}.md`
  link.click()
  URL.revokeObjectURL(url)
}
</script>

<template>
  <div class="app-shell" :class="{ oscuro: modoOscuro }">
    <div class="contenedor">
      <header class="top-bar">
        <div class="marca">
          <div class="caja-logo-stc">
            <img
              src="/images/logo-stc.png"
              alt="Logo Movilidad Integrada y Metro CDMX"
              class="img-logo-stc"
            />
          </div>
          <div class="textos-marca">
            <span class="kicker">CENTRAL INTEGRAL DE MOVILIDAD, CONEXIONES Y ENTORNO</span>
            <h1>Comparador Visual de Líneas · Red Metro</h1>
          </div>
        </div>

        <div class="acciones-top">
          <button type="button" class="btn-secundario" @click="modoTresColumnas = !modoTresColumnas">
            {{ modoTresColumnas ? 'Ver 2 líneas' : 'Ver 3 líneas' }}
          </button>
          <button type="button" class="btn-secundario" @click="modoOscuro = !modoOscuro">
            {{ modoOscuro ? '☀ Modo Claro' : '☾ Modo Oscuro' }}
          </button>
          <button type="button" class="btn-secundario" @click="rotarColumnas">
            ⇄ {{ modoTresColumnas ? 'Rotar' : 'Intercambiar' }}
          </button>
          <button type="button" class="btn-secundario" @click="descargarReporte">
            ⬇ Descargar .md
          </button>
          <button type="button" class="btn-primario" @click="copiarResumen">
            {{ copiado ? '✓ Copiado' : 'Copiar ficha' }}
          </button>
        </div>
      </header>

      <section class="barra-estado">
        <div class="bloque-reloj">
          <span class="reloj-etiqueta">HORA OFICIAL CDMX</span>
          <div class="reloj-hora">{{ horaActual || '--:--:--' }}</div>
          <div class="reloj-meta">{{ fechaActual }} · <strong>{{ franjaOperativa }}</strong></div>
        </div>

        <div class="bloque-clima" :style="{ borderLeftColor: climaActual.acento }">
          <div class="clima-cabecera">
            <div>
              <span class="reloj-etiqueta">SIMULADOR DE CLIMA Y ENTORNO</span>
              <div class="clima-titulo">
                <span>{{ climaActual.icono }} {{ climaActual.etiqueta }}</span>
                <span class="clima-temp">{{ climaActual.temp }}</span>
              </div>
            </div>

            <div class="clima-selector">
              <button
                v-for="(cfg, key) in climaConfig"
                :key="key"
                type="button"
                class="clima-btn"
                :class="{ activo: climaSeleccionado === key }"
                @click="climaSeleccionado = key as ClimaEscenario"
              >
                {{ cfg.icono }} {{ cfg.etiqueta.split(' ')[0] }}
              </button>
            </div>
          </div>
          <p class="clima-aviso">{{ climaActual.aviso }}</p>
        </div>
      </section>

      <section class="presets">
        <span class="presets-label">Rutas y comparativas sugeridas:</span>
        <button type="button" class="preset-chip" @click="aplicarPreset('l2', 'l8', 'l3')">Centro Histórico (L2 · L8 · L3)</button>
        <button type="button" class="preset-chip" @click="aplicarPreset('l1', 'l9', 'l7')">Poniente & Oriente (L1 · L9 · L7)</button>
        <button type="button" class="preset-chip" @click="aplicarPreset('l3', 'l12', 'l2')">Norte–Sur–Oriente (L3 · L12 · L2)</button>
        <button type="button" class="preset-chip" @click="aplicarPreset('l5', 'lb', 'l6')">Conexiones Norte & Aeropuerto (L5 · LB · L6)</button>
      </section>

      <section class="panel-control" :class="{ tres: modoTresColumnas }">
        <div class="campo">
          <label for="sel-izq">Columna A</label>
          <select id="sel-izq" v-model="izquierdaId">
            <option v-for="l in lineas" :key="l.id" :value="l.id">
              {{ l.nombre }} · {{ l.terminales }}
            </option>
          </select>
        </div>

        <div v-if="modoTresColumnas" class="campo">
          <label for="sel-cen">Columna B</label>
          <select id="sel-cen" v-model="centralId">
            <option v-for="l in lineas" :key="l.id" :value="l.id">
              {{ l.nombre }} · {{ l.terminales }}
            </option>
          </select>
        </div>

        <div class="campo">
          <label for="sel-der">{{ modoTresColumnas ? 'Columna C' : 'Columna B' }}</label>
          <select id="sel-der" v-model="derechaId">
            <option v-for="l in lineas" :key="l.id" :value="l.id">
              {{ l.nombre }} · {{ l.terminales }}
            </option>
          </select>
        </div>
      </section>

      <section class="panel-enlaces">
        <div class="bloque-enlace">
          <span class="etiqueta-mini">ENLACES DIRECTOS ENTRE LÍNEAS SELECCIONADAS</span>
          <div class="lista-puentes">
            <div v-for="p in puentesDirectos" :key="`${p.de}-${p.a}`" class="puente-item">
              <strong>{{ p.de }} ↔ {{ p.a }}:</strong>
              <span v-if="p.estaciones.length">{{ p.estaciones.join(', ') }}</span>
              <span v-else class="sin-enlace">Sin enlace directo entre sí</span>
            </div>
          </div>
        </div>

        <div class="bloque-enlace centrado">
          <span class="etiqueta-mini">CORRESPONDENCIAS COMPARTIDAS ({{ enlacesCompartidos.length }})</span>
          <div class="chips-comunes">
            <span v-for="c in enlacesCompartidos" :key="c" class="badge-compartida">{{ c }}</span>
            <span v-if="!enlacesCompartidos.length" class="sin-enlace">Sin correspondencias comunes</span>
          </div>
        </div>
      </section>

      <section class="barra-filtros-entorno">
        <input
          v-model="filtroTexto"
          type="search"
          class="input-busqueda"
          placeholder="Buscar estación, museo, plaza, concierto, Metrobús, Cablebús..."
        />
        <div class="filtros-cat">
          <button
            v-for="cat in ['Todas', 'Turismo', 'Entretenimiento', 'Cultura']"
            :key="cat"
            type="button"
            class="cat-btn"
            :class="{ activa: filtroCategoria === cat }"
            @click="filtroCategoria = cat as 'Todas' | 'Turismo' | 'Entretenimiento' | 'Cultura'"
          >
            {{ cat }}
          </button>
        </div>
      </section>

      <main class="grid-lineas" :class="{ tres: modoTresColumnas }">
        <article
          v-for="(item, idx) in lineasActivas"
          :key="`${item.id}-${idx}`"
          class="tarjeta-linea"
        >
          <div class="cabecera-color" :style="{ backgroundColor: item.color }">
            <div class="identidad-linea" :class="{ textoOscuro: !item.textoClaro }">
              <span class="circulo-num">{{ item.numero }}</span>
              <div>
                <div class="nombre-linea">{{ item.nombre }}</div>
                <div class="terminales-linea">{{ item.terminales }}</div>
              </div>
            </div>
            <span class="pill-km" :class="{ textoOscuro: !item.textoClaro }">
              {{ item.longitudKm }}
            </span>
          </div>

          <div class="cuerpo-tarjeta">
            <div class="meta-chips">
              <span class="meta-tag">{{ item.tipoEje }}</span>
              <span class="meta-tag">{{ item.correspondencias.length }} enlaces Metro</span>
              <span class="meta-tag">{{ item.otrosTransportes.length }} redes/CETRAM</span>
            </div>

            <p class="resumen">{{ item.resumen }}</p>

            <div class="bloque-info">
              <h3>Otros sistemas de transporte y CETRAM</h3>
              <div class="chips-transporte">
                <span v-for="otr in item.otrosTransportes" :key="otr" class="chip-transporte">
                  {{ otr }}
                </span>
              </div>
            </div>

            <div class="bloque-info">
              <h3>Turismo, cultura y entretenimiento ({{ entornoFiltrado(item).length }})</h3>
              <div class="lista-entorno">
                <div v-for="lug in entornoFiltrado(item)" :key="lug.nombre" class="item-entorno">
                  <div class="entorno-top">
                    <span class="cat-badge" :class="`cat-${lug.categoria.toLowerCase()}`">{{ lug.categoria }}</span>
                    <small class="est-cercana">Cerca de {{ lug.estacionCercana }}</small>
                  </div>
                  <strong>{{ lug.nombre }}</strong>
                </div>
                <p v-if="!entornoFiltrado(item).length" class="sin-coincidencias">
                  No hay lugares con ese filtro en esta línea.
                </p>
              </div>
            </div>

            <div class="bloque-info">
              <h3>Estaciones clave ({{ estacionesFiltradas(item).length }})</h3>
              <ul class="lista-estaciones">
                <li
                  v-for="est in estacionesFiltradas(item)"
                  :key="est"
                  class="item-estacion"
                  :class="{
                    destacada:
                      filtroTexto.trim().length > 0 &&
                      est.toLowerCase().includes(filtroTexto.trim().toLowerCase())
                  }"
                >
                  <span class="punto" :style="{ backgroundColor: item.color }" />
                  <span>{{ est }}</span>
                </li>
              </ul>
              <p v-if="!estacionesFiltradas(item).length" class="sin-coincidencias">
                No hay estaciones clave con ese filtro en esta línea.
              </p>
            </div>

            <div class="bloque-info">
              <h3>Correspondencias Metro</h3>
              <div class="chips-corr">
                <span
                  v-for="corr in item.correspondencias"
                  :key="corr"
                  class="chip-corr"
                  :class="{ activa: enlacesCompartidos.includes(corr) }"
                >
                  {{ corr }}
                </span>
              </div>
            </div>
          </div>
        </article>
      </main>
    </div>
  </div>
</template>

<style scoped>
.app-shell {
  min-height: 100vh;
  background: radial-gradient(circle at top right, #e2e8f0 0%, #f1f5f9 45%, #eef2f6 100%);
  color: #0f172a;
  font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  padding: 28px 18px 56px;
  transition: background-color 0.25s ease, color 0.25s ease;
}
.app-shell.oscuro {
  background: radial-gradient(circle at top right, #172554 0%, #0b1120 48%, #070b14 100%);
  color: #f8fafc;
}
.contenedor {
  max-width: 1280px;
  margin: 0 auto;
}
.top-bar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  margin-bottom: 18px;
}
.marca {
  display: flex;
  align-items: center;
  gap: 14px;
}
.escudo-stc {
  width: 58px;
  height: 58px;
  border-radius: 16px;
  background: linear-gradient(145deg, #ff6b2b, #ea4c10);
  color: #ffffff;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  line-height: 1.05;
  box-shadow: 0 10px 24px rgba(234, 76, 16, 0.32);
}
.escudo-top {
  font-weight: 900;
  font-size: 16px;
  letter-spacing: 0.06em;
}
.escudo-sub {
  font-weight: 700;
  font-size: 10px;
  letter-spacing: 0.14em;
  opacity: 0.92;
}
.kicker {
  display: block;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.08em;
  color: #64748b;
}
.oscuro .kicker {
  color: #94a3b8;
}
h1 {
  margin: 2px 0 0;
  font-size: 28px;
  font-weight: 850;
  letter-spacing: -0.02em;
}
.acciones-top {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.btn-secundario,
.btn-primario {
  border: 1px solid #cbd5e1;
  background: #ffffff;
  color: #0f172a;
  padding: 9px 13px;
  border-radius: 11px;
  font-weight: 650;
  font-size: 13px;
  cursor: pointer;
}
.oscuro .btn-secundario {
  background: rgba(30, 41, 59, 0.9);
  color: #f1f5f9;
  border-color: #334155;
}
.btn-primario {
  background: #0f172a;
  color: #ffffff;
  border-color: #0f172a;
}
.oscuro .btn-primario {
  background: #ff5a1f;
  border-color: #ff5a1f;
  color: #ffffff;
}
.barra-estado {
  display: grid;
  grid-template-columns: 320px 1fr;
  gap: 16px;
  margin-bottom: 16px;
}
.bloque-reloj,
.bloque-clima {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 16px 18px;
  box-shadow: 0 6px 20px rgba(15, 23, 42, 0.04);
}
.oscuro .bloque-reloj,
.oscuro .bloque-clima {
  background: rgba(17, 24, 39, 0.92);
  border-color: #1f2937;
}
.bloque-clima {
  border-left-width: 5px;
}
.reloj-etiqueta {
  display: block;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.08em;
  color: #64748b;
  margin-bottom: 4px;
}
.reloj-hora {
  font-size: 26px;
  font-weight: 900;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em;
}
.reloj-meta {
  font-size: 12px;
  color: #475569;
  margin-top: 4px;
  text-transform: capitalize;
}
.oscuro .reloj-meta {
  color: #cbd5e1;
}
.clima-cabecera {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}
.clima-titulo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 18px;
  font-weight: 800;
}
.clima-temp {
  font-size: 14px;
  padding: 2px 9px;
  border-radius: 999px;
  background: #e0f2fe;
  color: #0369a1;
  font-weight: 800;
}
.clima-selector {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.clima-btn {
  border: 1px solid #cbd5e1;
  background: #f8fafc;
  color: #334155;
  padding: 5px 10px;
  border-radius: 999px;
  font-size: 11.5px;
  font-weight: 700;
  cursor: pointer;
}
.oscuro .clima-btn {
  background: #1e293b;
  color: #e2e8f0;
  border-color: #334155;
}
.clima-btn.activo {
  background: #0f172a;
  color: #ffffff;
  border-color: #0f172a;
}
.oscuro .clima-btn.activo {
  background: #38bdf8;
  color: #0f172a;
  border-color: #38bdf8;
}
.clima-aviso {
  margin: 10px 0 0;
  font-size: 13px;
  color: #475569;
  line-height: 1.45;
}
.oscuro .clima-aviso {
  color: #cbd5e1;
}
.presets {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-bottom: 16px;
}
.presets-label {
  font-size: 12px;
  font-weight: 700;
  color: #64748b;
  margin-right: 4px;
}
.preset-chip {
  border: 1px solid #cbd5e1;
  background: #ffffff;
  color: #334155;
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
}
.oscuro .preset-chip {
  background: #1e293b;
  color: #e2e8f0;
  border-color: #334155;
}
.panel-control {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 18px;
  margin-bottom: 14px;
}
.panel-control.tres {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
.oscuro .panel-control {
  background: rgba(17, 24, 39, 0.92);
  border-color: #1f2937;
}
.campo {
  display: flex;
  flex-direction: column;
  gap: 7px;
}
.campo label {
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
}
.campo select {
  padding: 11px 12px;
  border-radius: 10px;
  border: 1px solid #cbd5e1;
  background: #f8fafc;
  color: #0f172a;
  font-size: 14px;
  font-weight: 600;
}
.oscuro .campo select {
  background: #1e293b;
  color: #f8fafc;
  border-color: #334155;
}
.panel-enlaces {
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  gap: 16px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 16px 18px;
  margin-bottom: 14px;
}
.oscuro .panel-enlaces {
  background: rgba(17, 24, 39, 0.92);
  border-color: #1f2937;
}
.etiqueta-mini {
  display: block;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.07em;
  color: #64748b;
  margin-bottom: 8px;
}
.lista-puentes {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 13px;
}
.puente-item {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.sin-enlace {
  color: #94a3b8;
  font-size: 12px;
}
.bloque-enlace.centrado {
  border-left: 1px solid #e2e8f0;
  padding-left: 16px;
}
.oscuro .bloque-enlace.centrado {
  border-left-color: #1f2937;
}
.chips-comunes {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.badge-compartida {
  background: #dbeafe;
  color: #1d4ed8;
  font-size: 12px;
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 999px;
}
.barra-filtros-entorno {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: center;
  margin-bottom: 20px;
}
.input-busqueda {
  flex: 1 1 280px;
  box-sizing: border-box;
  padding: 12px 16px;
  border-radius: 12px;
  border: 1px solid #cbd5e1;
  background: #ffffff;
  color: #0f172a;
  font-size: 14px;
}
.oscuro .input-busqueda {
  background: rgba(17, 24, 39, 0.92);
  color: #f8fafc;
  border-color: #1f2937;
}
.filtros-cat {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.cat-btn {
  border: 1px solid #cbd5e1;
  background: #ffffff;
  color: #334155;
  padding: 9px 13px;
  border-radius: 11px;
  font-size: 12.5px;
  font-weight: 700;
  cursor: pointer;
}
.oscuro .cat-btn {
  background: #1e293b;
  color: #e2e8f0;
  border-color: #334155;
}
.cat-btn.activa {
  background: #ff5a1f;
  color: #ffffff;
  border-color: #ff5a1f;
}
.grid-lineas {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}
.grid-lineas.tres {
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
@media (max-width: 980px) {
  .barra-estado,
  .panel-control,
  .panel-control.tres,
  .panel-enlaces,
  .grid-lineas,
  .grid-lineas.tres {
    grid-template-columns: 1fr;
  }
  .bloque-enlace.centrado {
    border-left: none;
    border-top: 1px solid #e2e8f0;
    padding-left: 0;
    padding-top: 12px;
  }
}
.tarjeta-linea {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 12px 28px rgba(15, 23, 42, 0.06);
}
.oscuro .tarjeta-linea {
  background: rgba(17, 24, 39, 0.95);
  border-color: #1f2937;
}
.cabecera-color {
  padding: 18px 20px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 10px;
  color: #ffffff;
}
.cabecera-color .textoOscuro {
  color: #111827;
}
.identidad-linea {
  display: flex;
  align-items: center;
  gap: 12px;
}
.circulo-num {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: 2px solid currentColor;
  display: grid;
  place-items: center;
  font-weight: 900;
  font-size: 17px;
  flex-shrink: 0;
}
.nombre-linea {
  font-size: 19px;
  font-weight: 800;
}
.terminales-linea {
  font-size: 12px;
  opacity: 0.92;
  margin-top: 2px;
}
.pill-km {
  background: rgba(255, 255, 255, 0.22);
  padding: 5px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;
}
.pill-km.textoOscuro {
  background: rgba(17, 24, 39, 0.12);
}
.cuerpo-tarjeta {
  padding: 20px;
}
.meta-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 12px;
}
.meta-tag {
  font-size: 11px;
  font-weight: 700;
  padding: 4px 9px;
  border-radius: 999px;
  background: #f1f5f9;
  color: #334155;
}
.oscuro .meta-tag {
  background: #1e293b;
  color: #cbd5e1;
}
.resumen {
  margin: 0 0 14px;
  font-size: 13.5px;
  line-height: 1.5;
  color: #475569;
}
.oscuro .resumen {
  color: #cbd5e1;
}
.bloque-info {
  padding-top: 14px;
  margin-top: 14px;
  border-top: 1px solid #e2e8f0;
}
.oscuro .bloque-info {
  border-top-color: #1f2937;
}
.bloque-info h3 {
  margin: 0 0 10px;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #64748b;
}
.chips-transporte {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.chip-transporte {
  font-size: 11.5px;
  font-weight: 650;
  padding: 5px 9px;
  border-radius: 8px;
  background: #ecfeff;
  color: #0e7490;
  border: 1px solid #cffafe;
}
.oscuro .chip-transporte {
  background: rgba(14, 116, 144, 0.22);
  color: #67e8f9;
  border-color: rgba(103, 232, 249, 0.22);
}
.lista-entorno {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.item-entorno {
  padding: 9px 11px;
  border-radius: 10px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.oscuro .item-entorno {
  background: #1e293b;
  border-color: #334155;
}
.item-entorno strong {
  font-size: 13px;
}
.entorno-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.cat-badge {
  font-size: 10px;
  font-weight: 800;
  text-transform: uppercase;
  padding: 2px 7px;
  border-radius: 999px;
}
.cat-turismo {
  background: #fef3c7;
  color: #92400e;
}
.cat-entretenimiento {
  background: #fce7f3;
  color: #9d174d;
}
.cat-cultura {
  background: #ede9fe;
  color: #5b21b6;
}
.est-cercana {
  font-size: 11px;
  color: #64748b;
}
.oscuro .est-cercana {
  color: #94a3b8;
}
.lista-estaciones {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 7px;
}
.item-estacion {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12.5px;
  font-weight: 500;
  padding: 6px 8px;
  border-radius: 8px;
  background: #f8fafc;
}
.oscuro .item-estacion {
  background: #1e293b;
}
.item-estacion.destacada {
  outline: 2px solid #2563eb;
  background: #eff6ff;
  color: #0f172a;
  font-weight: 700;
}
.punto {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}
.sin-coincidencias {
  font-size: 13px;
  color: #64748b;
  margin: 0;
}
.chips-corr {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.chip-corr {
  font-size: 12px;
  font-weight: 600;
  padding: 4px 9px;
  border-radius: 8px;
  background: #f1f5f9;
  color: #334155;
}
.oscuro .chip-corr {
  background: #1e293b;
  color: #e2e8f0;
}
.chip-corr.activa {
  background: #dbeafe;
  color: #1d4ed8;
  font-weight: 800;
}
</style>