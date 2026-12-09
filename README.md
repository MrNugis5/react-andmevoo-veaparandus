latestSearchRef.current = event.target.value;
            setSearch(latestSearchRef.current);
          }} />
          
        <select value={category} onChange={event => {
          setCategory(event.target.value);
          setSearch(latestSearchRef.current);
