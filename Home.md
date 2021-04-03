# redgnu-config

A Guice module for injecting typesafe configurations from property files using annotations and constructor injection.

* Use any configuration source, including .properties and .yaml. Add your own by implementing ConfigSource.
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

        final String textValue;
        final Optional<String> notSpecifiedTextValue;
        final boolean boolValue;
        final BigDecimal bigDecimalValue;
        final double doubleValue;
        final String textListText;
        final List<String> textList;
        final List<BigDecimal> bigDecimalList;
        final SortedSet<Integer> sortedSet;
        final Map<Integer, Integer> integerMap;
        final SortedMap<Integer, String> sortedMap;
        final NavigableMap<String, String> stringMap;

        @Inject
        public ConfigConsumer(@Config("text") String textValue,
                              @Config("not-specified") Optional<String> notSpecifiedTextValue,
                              @Config("boolean") boolean boolValue,
                              @Config("float") BigDecimal bigDecimalValue,
                              @Config("float") double doubleValue,
                              @Config("list") String textListText,
                              @Config("list") List<String> textList,
                              @Config("list") List<BigDecimal> bigDecimalList,
                              @Config("list") SortedSet<Integer> sortedSet,
                              @Config("map") Map<Integer, Integer> integerMap,
                              @Config("map") SortedMap<Integer, String> sortedMap,
                              @Config("map") NavigableMap<String, String> stringMap) {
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
