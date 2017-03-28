Welcome to the SpringFundamental wiki!

Wiring by reference:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"/>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl">
		<property name="employeeRepository" ref="employeeRepository"/>
	</bean>
    </beans>

Wiring by constructor:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"/>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl">
		<constructor-arg index="0" ref="employeeRepository"/>
	</bean>
    </beans>

AutoWiring by constructor:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"/>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl" autowire="constructor"/>
    </beans>

AutoWiring by type:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"/>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl" autowire="byType"/>
    </beans>

AutoWiring by name:

    <beans>
	<bean name="employeeRepository" class="com.bhajan.repository.EmployeeRepositoryStubImpl"/>
	<bean name="employeeService" class="com.bhajan.service.EmployeeServiceImpl" autowire="byName"/>
    </beans>

Annotation based autowiring

Member variable

        @Service("employeeService")
        public class EmployeeServiceImpl implements EmployeeService {
	
	@Autowired
	private EmployeeRepositoryStub employeeRepository;

	@Override
	public List<Employee> findAll() {
		return employeeRepository.findAll();
	}

By setter

	private EmployeeRepositoryStub employeeRepository;

	@Autowired
	public void setEmployeeRepository(EmployeeRepositoryStub employeeRepository) {
		this.employeeRepository = employeeRepository;
	}

By constructor

	private EmployeeRepositoryStub employeeRepository;

	@Autowired
	public EmployeeServiceImpl(EmployeeRepositoryStub employeeRepository){
		this.employeeRepository = employeeRepository;
	}