# redgnu-config

A Guice module for injecting typesafe configurations from property files using annotations and constructor injection.

* Use any property source, including .properties and .yaml. Add your own by implementing ConfigSource.
* Use the built-in property annotation, or use your own.
* Use the built-in type converters, or add your own.

## Injecting a property

Consider this YAML property file.

### YAML File

    boolean: true  
    integer: 3  
    float: 3.14  
    text: This is a text sequence  
    list:  
        - 1  
        - 2  
        - 3  
    map:  
        1: 1  
        3: 9  
        2: 4  

### Inject values into your Guice object
    
    ...
    import com.swieghelm.redgnu.config.extension.vanilla.Config;
    ...
    public class ConfigConsumer {

        private final String textValue;
        private final Optional<String> notSpecifiedTextValue;
        private final boolean boolValue;
        private final BigDecimal bigDecimalValue;
        private final double doubleValue;
        private final String textListText;
        private final List<String> textList;
        private final List<BigDecimal> bigDecimalList;
        private final SortedSet<Integer> sortedSet;
        private final Map<Integer, Integer> integerMap;
        private final SortedMap<Integer, String> sortedMap;
        private final NavigableMap<String, String> stringMap;

        @Inject
        public ConfigConsumer(final @Config("text") String textValue,
                              final @Config("not-specified") Optional<String> notSpecifiedTextValue,
                              final @Config("boolean") boolean boolValue,
                              final @Config("float") BigDecimal bigDecimalValue,
                              final @Config("float") double doubleValue,
                              final @Config("list") String textListText,
                              final @Config("list") List<String> textList,
                              final @Config("list") List<BigDecimal> bigDecimalList,
                              final @Config("list") SortedSet<Integer> sortedSet,
                              final @Config("map") Map<Integer, Integer> integerMap,
                              final @Config("map") SortedMap<Integer, String> sortedMap,
                              final @Config("map") NavigableMap<String, String> stringMap) {
            this.textValue = textValue;
            this.notSpecifiedTextValue = notSpecifiedTextValue;
            this.boolValue = boolValue;
            this.bigDecimalValue = bigDecimalValue;
            this.doubleValue = doubleValue;
            this.textListText = textListText;
            this.textList = textList;
            this.bigDecimalList = bigDecimalList;
            this.sortedSet = sortedSet;
            this.integerMap = integerMap;
            this.sortedMap = sortedMap;
            this.stringMap = stringMap;
        }

    }

### Install the module
 
        final InputStream yamlInput = getClass().getClassLoader().getResourceAsStream("simple.yaml");
        configModule = ConfigModule.newBuilder()
                                   .setConfigSource(
                                           new YamlSource(yamlInput))
                                   .setDiscovery(
                                           new ReflectionsInjectionDiscovery(getClass().getPackage(),
                                                   new DefaultDescriptionDiscovery()))
                                   .setTypeConversion(
                                           new TypeConversions(
                                                   new JavaStandardScalarConversions(),
                                                   new JavaStandardCollectionConversions()))
                                   .build();
        injector = Guice.createInjector(configModule);

### Inject the properties

        final ConfigConsumer configConsumer = injector.getInstance(ConfigConsumer.class);
        assertThat(configConsumer.textValue, equalTo("This is a text sequence"));
        assertThat(configConsumer.notSpecifiedTextValue, equalTo(Optional.empty()));
        assertThat(configConsumer.boolValue, equalTo(true));
        assertThat(configConsumer.bigDecimalValue, equalTo(new BigDecimal("3.14")));
        assertThat(configConsumer.doubleValue, equalTo(3.14D));
        assertThat(configConsumer.textListText, equalTo("[1, 2, 3]"));
        assertThat(configConsumer.textList, equalTo(asList("1", "2", "3")));
        assertThat(configConsumer.bigDecimalList, equalTo(asList(
                new BigDecimal("1"), new BigDecimal("2"), new BigDecimal("3"))));
        assertThat(configConsumer.sortedSet, equalTo(new TreeSet<>(Arrays.asList(1, 2, 3))));
        assertThat(configConsumer.integerMap, equalTo(new HashMap<Integer, Integer>() {
            {
                put(1, 1);
                put(2, 4);
                put(3, 9);
            }
        }));
        assertThat(configConsumer.sortedMap, equalTo(new TreeMap<Integer, String>() {
            {
                put(1, "1");
                put(2, "4");
                put(3, "9");
            }
        }));
        assertThat(configConsumer.stringMap, equalTo(new TreeMap<String, String>() {
            {
                put("1", "1");
                put("2", "4");
                put("3", "9");
            }
        }));
